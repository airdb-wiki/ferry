# 16. 长连接治理与 `ferry-conn` 架构设计（单节点 5 万级并发基线）

> **核心目标**：面向**单节点 50,000（5 万级）并发在线长连接**的务实生产目标（横向扩容 10~20 节点即可轻松支撑百万级集群），将长连接生命周期治理沉淀为独立的基础设施 Crate **`crates/ferry-conn`**。在**无需折腾内核极端参数、无需绑定多源副 IP、兼容标准容器 `ulimit -n 65535`** 的前提下，统一托管 **WebSocket `101`**、**AI / MCP SSE 流**、**Egress `HTTP CONNECT` 隧道**与 **L4 TCP / UDP 持久流**，实现**可控内存占用、半开死连自动收敛、存活期实时透视、秒级定向掐断（Kill）以及发布零损优雅排空（Graceful Drain）**。

---

## 1. 为什么锚定“单节点 5 万级”是最佳工程甜点位？

将单节点设计目标锚定在 **50,000 并发长连接**（而非过度设计百万级 C1000K），能带来巨大的架构简洁性与运维收益，同时避开大量底层陷阱：

| 工程维度 | 盲目追求单机 100 万 (C1000K) 的代价 | **锚定单机 5 万级 (50K) 的工程优势** |
| :--- | :--- | :--- |
| **回源四元组端口限制** | 单源 IP 只有 ~6 万临时端口，必须给宿主机绑多张虚拟网卡/副 IP 池轮询 | **单网卡单默认源 IP 天然够用**（Linux 默认临时端口范围即可覆盖 5 万并发回源，零网络改造） |
| **系统 `ulimit` 与容器兼容** | 必须改宿主机 `/proc/sys/fs/nr_open` 至数百万，普通 K8s Pod 默认权限跑不起来 | **标准 `ulimit -n 65535` ~ `131072` 直接运行**，与常规 Docker / K8s 部署完全兼容 |
| **双向流转发复杂度** | 必须绕过 Hyper `Upgraded` 抽象手写裸 FD 就绪池与收缩内核 `SO_RCVBUF`，牺牲单流吞吐 | 直接使用**紧凑缓冲（`4KB`~`8KB`）的 `ManagedRelay`**，5 万满载仅占 **~400 MB** 缓冲内存，且完美兼容 `TcpStream`、`TlsStream` 与 `hyper::upgrade::Upgraded`，保留内核 TCP 自动调优的高吞吐能力 |
| **在线连接表巡检开销** | 百万级表项需要复杂时间轮与自定义无锁内存分配器 | 直接复用工作区现有的分片并发 `DashMap`：5 万条连接元数据仅占 **~12 MB 内存**，后台每 5 秒全表轻扫一次空闲超时耗时 **< 1.5 ms** |
| **故障爆炸半径** | 单机挂掉瞬间冲击 100 万客户端重连雪崩 | 单节点控制在 5 万以内，多副本水平扩展更平滑，单机滚动重启摘流半径完全可控 |

---

## 2. 当前痛点与 `crates/ferry-conn` 分层位置

### 2.1 立项时（`v0.1.0-beta.2`）在 5 万长连接下的 4 个缺口

> 以下缺口已由 `crates/ferry-conn` 在 `v0.1.0` 中补齐，此处保留作为设计背景。

1. **半开僵尸连接（Half-Open）回收未统一**：手机切网、NAT 表静默老化或客户端掉电不发 `FIN` 时，缺少统一的内核 `TCP Keepalive` 与双向空闲超时（`idle_timeout_secs`）兜底，跑满几天会慢慢耗尽 5 万连接配额。
2. **长连接“存活期”观测盲区**：目前 `FlightRecorder` 仅在连接**断开时**才写入记录；一条存活数小时的 WebSocket / `CONNECT` / SSE 连接在存活期间无法查看实时字节流速，也无法列出“当前谁连在网关上”。
3. **安全应急无法切断“已建立”的存量隧道**：切 `Lockdown` 或封禁恶意 IP 时能拦住新请求，但攻击者/失陷 Agent 此前已经建好的 `CONNECT` 或 WebSocket 长隧道仍在继续传数据，缺少秒级踢流能力。
4. **滚动重启缺少优雅排空（Graceful Drain）**：停机直接 `abort` 会导致数万长连接同一毫秒断线重连；需要 `/ping` 提前返回 `503` 摘流 + 等待活跃流自然排空的状态机。

### 2.2 Workspace 无环依赖拓扑（DAG）

在 `ferry-core` 之上新增 **`crates/ferry-conn`**（仅依赖工作区已有的 `ferry-core`、`tokio`、`socket2`、`dashmap`、`parking_lot`、`bytes`、`http`、`http-body`、`serde`，**零新增第三方外部依赖**）：

```mermaid
flowchart TD
    CORE["ferry-core<br/>(基础类型 · AtomicPosture · MetricsStore)"] --> CONN["crates/ferry-conn (新增 · 50K 基线)<br/>SocketTuner · ConnAdmission · ConnRegistry<br/>ManagedRelay · DrainCoordinator"]
    CONN --> TRANS["ferry-transport<br/>(TLS · L4 TCP/UDP · HttpKeepAlivePool)"]
    CONN --> UP["ferry-upstream<br/>(WLC 活跃连接调度)"]
    CONN --> ING["ferry-ingress<br/>(WebSocket 101 · AI/MCP SSE Streaming)"]
    CONN --> EGR["ferry-egress<br/>(HTTP CONNECT 持久隧道)"]
    TRANS & UP & ING & EGR --> PROXY["ferry-proxy & ferry-ctl<br/>(:9090 /api/conns* · Lockdown 联动清退 · ferry-ctl conn)"]
```

---

## 3. `crates/ferry-conn` 五大子模块详细设计

### 3.1 `SocketTuner`：内核级 Socket 保活与低延迟调优

通过 `socket2::SockRef` 在 `accept`（入站）和 `connect`（出站）后统一施加跨平台（Linux / macOS）参数，**不强改内核 `SO_RCVBUF`/`SO_SNDBUF`** 以保留大文件/高吞吐流媒体的内核自动窗口调优能力：

- **`TCP_NODELAY = true`**：消除 WebSocket 交互帧与 AI Token 流式输出的 Nagle 延迟。
- **`SO_KEEPALIVE` 三元组**：
  - `keepalive_idle_secs = 60`（静默 60 秒触发内核保活探测）
  - `keepalive_interval_secs = 15`（探测包间隔 15 秒）
  - `keepalive_retries = 3`（连续 3 次无响应由内核直接判定死连并唤醒 Tokio 回收 FD）

---

### 3.2 `ConnAdmission`：四级并发水位准入 + RAII `ConnPermit`

保护单节点 50,000 连接预算不被单一租户或异常客户端打满：

```mermaid
flowchart LR
    ACC["新建连接进入"] --> G["① Global 上限<br/>max_global_conns (50,000)"]
    G --> L["② Listener 上限<br/>listener.max_conns"]
    L --> I["③ 单 IP 上限<br/>max_conns_per_ip (512)"]
    I --> T["④ 租户上限 (L7 识别后)<br/>tenants.<id>.max_conns"]
    T --> PERMIT["签发 RAII ConnPermit<br/>(Drop 时自动逆序原子扣减)"]
```

- **85% 软水位联动（Soft Watermark）**：当全局在线连接超过 `42,500`（`85%`）时，`ConnAdmission::is_above_soft_watermark()` 返回 `true`，后台空闲巡检器自动将空闲淘汰阈值减半（如从 `300s` 收紧至 `150s`），优先腾退僵尸/冷连接。
- **100% 硬水位拒绝**：L4 直接关闭新建 Socket；L7 返回 `503 Service Unavailable`（`ING_CONN_LIMIT_EXCEEDED` / `EGR_CONN_LIMIT_EXCEEDED`）。

---

### 3.3 `ConnRegistry`：基于 `DashMap` 的实时在线连接表与一键踢流

针对 5 万级规模，直接使用分片 `DashMap<u64, Arc<LiveConnMeta>>` 即可获得极佳读写性能与极简代码维护性：

- **注册与析构（RAII `TrackedConnGuard`）**：
  - 仅在连接升级为长连接（或建立 L4/CONNECT/SSE 会话）时 `insert` 一次，在连接结束 `Drop` 时 `remove` 一次；
  - **数据包转发期零 Map 查找、零锁竞争**，仅通过本地持有的 `Arc<LiveConnMeta>` 执行 `AtomicU64::fetch_add(..., Ordering::Relaxed)` 实时刷新 `bytes_in`、`bytes_out` 与 `last_active_epoch_sec`。
- **连接元数据（`LiveConnMeta`）**：
  - `conn_id: u64`（全局单调递增 ID）
  - `protocol: ConnProtocol`（`WebSocket` | `SseStream` | `EgressConnect` | `L4Tcp` | `L4Udp`）
  - `direction: TrafficDirection`（`Ingress` | `Egress`）
  - `listener: String`、`tenant: String`、`route_or_policy: Option<String>`
  - `client_ip: IpAddr`、`auth_user: Option<String>`、`target: String`
  - `established_epoch_sec: u64`、`bytes_in: AtomicU64`、`bytes_out: AtomicU64`、`last_active_epoch_sec: AtomicU64`
  - `kill_tx: watch::Sender<Option<KillReason>>`
- **后台轻量巡检器（`IdleReaper`）**：
  - 单一后台协程每 **5 秒** 遍历一次 `DashMap`（5 万条仅耗时 ~1ms），若 `now - last_active > effective_idle_timeout` 或 `max_lifetime_secs` 到期，直接通过 `kill_tx` 发送 `KillReason::IdleTimeout` / `MaxLifetime` 终止该连接。
- **多维批量踢流（`kill_by_filter`）**：
  - 支持按 `conn_id`、`client_ip`、`tenant`、`protocol` 或 `all_untrusted`（联动红蓝对抗 `Lockdown` 态势）一键触发 `kill_tx`，毫秒级中断目标存量长连接。

---

### 3.4 `ManagedRelay` 与 `TrackedStreamBody`：统一双向流与 SSE 托管

不侵入 Hyper / Rustls 内部实现，直接面向通用 `AsyncRead + AsyncWrite`（同时兼容 `TcpStream`、`TlsStream` 与 `hyper::upgrade::Upgraded`）：

1. **全双工隧道转发（`relay_bidirectional_managed`）**：
   - 使用紧凑可配缓冲区（默认单向 `4KB`、双向共 `8KB`，可通过 `relay_buffer_size_bytes` 调整；5 万并发满载仅 ~400MB，连接关闭立即释放）；
   - **实时流量刷盘**：不同于标准 `copy_bidirectional` 要等连接彻底断开才返回总字节数，`ManagedRelay` 每搬运一个数据块就实时累加 `LiveConnMeta.bytes_in` / `bytes_out` 并刷新 `last_active_epoch_sec`，让管理员在连接存活的任意时刻都能看到实时吞吐量；
   - **`tokio::select!` 控制抢占**：在双向搬运的同时监听 `kill_rx` 与 `drain_rx`，一旦收到后台踢流、空闲超时或停机排空超时信号，立即优雅 `shutdown()` 双向流并返回精确的 `RelayCloseReason`（写入 `FlightRecorder` 与 `ferry-audit`）。
2. **单向长流包装（`TrackedStreamBody` 面向 AI / MCP SSE）**：
   - 包裹 Ingress `BufferingMode::Streaming` 的响应 `Body`，每流经一个 `Frame` 自动更新在线连接表的 `bytes_out` 与活跃时间戳，并在 `kill_rx` 触发时立即截断流，补齐 AI 长流式输出的可观测与应急熔断闭环。

---

### 3.5 `DrainCoordinator`：滚动发布优雅排空状态机

```mermaid
stateDiagram-v2
    [*] --> Serving: 正常服务 (/ping -> 200 pong)
    Serving --> Draining: POST /api/conns/drain 或收到 SIGTERM
    Draining --> Terminated: 在线长连接归零 或 到达 graceful_shutdown_secs
    Terminated --> [*]
```

1. 进入 `Draining` 后，若开启 `drain_healthcheck_503 = true`，Admin `/ping` 立即返回 `503 Service Unavailable (draining)`，通知前置 K8s Service / SLB / Nginx 先把新流量切走；
2. 新到达的普通 HTTP 请求自动附带 `Connection: close` 劝退长连接复用；
3. 存量 WebSocket / SSE / `CONNECT` / L4 连接在 `graceful_shutdown_secs`（默认 `30s`）窗口内继续正常服务直至自然结束；若全部提前归零则立即秒级退出，若到期仍有残余连接则广播 `KillReason::GracefulDrainTimeout` 统一落盘审计后安全退出。

---

## 4. `[connections]` 配置规范（5 万级开箱即用默认值）

```toml
[connections]
# 1. 四级并发连接水位保护（单机 5 万级默认基线，适配标准 ulimit -n 65535）
max_global_conns = 50000           # 节点全局最大并发连接数
soft_watermark_ratio = 0.85        # 超 42,500 连接时自动减半空闲超时，加速清理冷连接
max_conns_per_ip = 512             # 单客户端真实 IP 最大并发连接数（0 = 不限）

# 2. 内核级 TCP 保活与低延迟 (SocketTuner)
tcp_nodelay = true
tcp_keepalive_idle_secs = 60       # 静默 60s 发送内核保活探测包
tcp_keepalive_interval_secs = 15
tcp_keepalive_retries = 3          # 连续 3 次无响应自动清理半开死连接

# 3. 托管转发与生命周期超时 (ManagedRelay & IdleReaper)
relay_buffer_size_bytes = 4096     # 单向转发缓冲区 (4KB，双向共 8KB；5 万满载约 400MB)
idle_timeout_secs = 300            # 双向无任何数据流转空闲超时 (5 分钟)
max_lifetime_secs = 0              # 单连接最长存活秒数 (0 = 不限制)

# 4. 优雅排空 (DrainCoordinator)
drain_healthcheck_503 = true       # 排空期 /ping 返回 503 配合 K8s/SLB 零损摘流
```

---

## 5. 控制面 API、CLI 与监控指标

### 5.1 Admin API（`:9090`，受四角色 RBAC 保护）
- **`GET /api/conns`**：查询实时在线长连接列表（支持按 `protocol`、`direction`、`tenant`、`ip`、`sort=bytes|age|idle`、`limit` 过滤，返回连接存活秒数、实时收发字节、对端目标等）。
- **`GET /api/conns/stats`**：返回当前总活跃连接、各协议活跃分布、软硬水位状态、累计拒绝数、累计踢流数及当前 `draining` 状态。
- **`POST /api/conns/kill`**（仅限 `admin` / `ops` / `sec`）：按 `conn_id`、`client_ip`、`tenant` 或 `protocol` 秒级批量掐断存量连接。
- **`POST /api/conns/drain`**（仅限 `admin` / `ops`）：触发节点进入优雅摘流排空态。

### 5.2 `ferry-ctl conn` 命令行工具
```bash
# 查看单机 50K 水位仪表盘与各协议实时在线分布
ferry-ctl conn stats --admin 127.0.0.1:9090

# 查看当前流量最大或存活最久的在线长连接（WebSocket / SSE / CONNECT / L4）
ferry-ctl conn ls --protocol websocket --limit 30

# 应急响应：秒级掐断指定 IP 或租户正在传输中的所有存量长连接
ferry-ctl conn kill --ip 203.0.113.42
ferry-ctl conn kill --tenant compromised_tenant

# 滚动发布前手动触发排空
ferry-ctl conn drain
```

### 5.3 Prometheus `/metrics` 新增指标
- `ferry_conn_active{protocol="websocket|sse_stream|egress_connect|l4_tcp|l4_udp"}`
- `ferry_conn_global_limit` / `ferry_conn_draining`
- `ferry_conn_rejected_total{level="global|listener|tenant|ip"}`
- `ferry_conn_killed_total{reason="admin_kill|security_lockdown|idle_timeout|max_lifetime|drain_timeout"}`

---

## 6. 落地实施拆解（Implementation Plan）

1. **Step 1 — 新建 `crates/ferry-conn`**：实现 `SocketTuner`、`ConnAdmission`（四级水位 + RAII `ConnPermit`）、`ConnRegistry` + `IdleReaper`、`ManagedRelay`（含 `relay_bidirectional_managed` 与 `TrackedStreamBody`）及 `DrainCoordinator`，补齐完整单元测试；同步更新根 `Cargo.toml` 与 `Dockerfile`。
2. **Step 2 — 接入四条长连接数据面**：
   - `ferry-ingress`：WebSocket `101` 隧道与 `BufferingMode::Streaming` SSE 流统一接入 `ConnAdmission` + `ConnRegistry` + `ManagedRelay` / `TrackedStreamBody`；
   - `ferry-egress`：`HTTP CONNECT` 隧道接入 `ConnAdmission` + `ConnRegistry` + `ManagedRelay`；
   - `ferry-transport::l4`：L4 TCP / UDP 流接入 `ConnAdmission` + `ConnRegistry` + `ManagedRelay`；
   - `ferry-proxy`：切 `SecurityPosture::Lockdown` 时可选联动踢断非信任连接，停机路径接入 `DrainCoordinator`。
3. **Step 3 — 配置、Admin API 与 CLI 收口**：`ferry-config` 增加 `[connections]` Schema 与校验，Admin `:9090` 增加 `/api/conns*`（含 `/ping` 排空态 `503` 联动与 RBAC 授权），`ferry-ctl` 增加 `ferry-ctl conn stats/ls/kill/drain`，并编写在线透视 + 秒级踢流 + 优雅排空的 E2E 集成测试。
