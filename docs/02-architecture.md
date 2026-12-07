# 02. 总体架构设计

Ferry 采用 **“内核统一、按需组合、双模态运行”** 的架构。核心运行时始终围绕干净的边界划分展开，使单机模式与分布式集群模式复用同一套数据面内核和配置模型。

---

## 1. 双模态部署拓扑

### 模式 A：Standalone 单机模式（对标 Pingap / Gately）

适合个人服务器、中小团队 API 网关、边缘单节点或本地开发测试。只需运行一个 `ferry` 二进制文件：

```mermaid
flowchart TB
    Client["Client Traffic (HTTP/1/2/3, TLS, TCP/UDP, SSH)"]
    Admin["Browser / CLI"]

    subgraph FerrySingle["ferry (Single Binary)"]
        Listener["Ingress Listeners & Protocol Mux"]
        Pipeline["L7 Plugin Pipeline & WAF"]
        Cache["Local Multi-Tier Cache"]
        Escaper["Egress Escapers"]
        EmbeddedUI["Embedded Admin UI & 15m Metrics"]
        LocalStore["Local Config Store (TOML/YAML + SQLite)"]
        ACME["Built-in ACME & DDNS Worker"]
    end

    FW["ferry-fw (Optional Privilege-Separated Daemon)"]
    Origin["Upstreams / Origins / Next-Hop Proxy"]

    Client --> Listener --> Pipeline --> Cache --> Escaper --> Origin
    Admin --> EmbeddedUI --> LocalStore
    LocalStore -. "Atomic Hot Reload" .-> Listener
    LocalStore -. "Atomic Hot Reload" .-> Pipeline
    Pipeline -. "Ban IP (Unix Sock)" .-> FW
```

### 模式 B：Cluster 分布式集群模式（对标 GoEdge / VEY 企业部署）

适合自建 CDN、多地域边缘安全加速、多租户网关集群。控制面、数据面与高敏组件按需独立伸缩：

```mermaid
flowchart TB
    Browser["Web Console / OpenAPI / Terraform"]

    subgraph ControlPlane["Control Plane"]
        AdminUI["ferry-admin (Web UI)"]
        Control["ferry-control (gRPC + REST API)"]
        DB["Metadata Store (PostgreSQL / MySQL / etcd)"]
        Scheduler["Tasks: ACME / DNS / HealthCheck / BanSync"]
    end

    subgraph SecurityPlane["Optional Security Plane"]
        Keyless["ferry-keyless (Private Key Signing Server)"]
    end

    subgraph EdgeCluster["Edge Data Plane (N x ferry-node)"]
        Node1["ferry-node #1 + ferry-fw"]
        Node2["ferry-node #2 + ferry-fw"]
    end

    subgraph Observability["Observability"]
        Metrics["Prometheus / OTel / ClickHouse"]
    end

    Browser --> AdminUI --> Control
    Control <--> DB
    Control <--> Scheduler
    Control <== "gRPC Bi-Directional Stream\n(Snapshot / Delta / Commands)" ==> Node1
    Control <== "gRPC Bi-Directional Stream\n(Snapshot / Delta / Commands)" ==> Node2
    Node1 -. "TLS Handshake Sign" .-> Keyless
    Node2 -. "TLS Handshake Sign" .-> Keyless
    Node1 -. "Access Log / Metrics" .-> Metrics
    Node2 -. "Access Log / Metrics" .-> Metrics
```

---

## 2. 组件拆分与职责边界

| 组件 | 必选性 | 职责说明 |
| :--- | :--- | :--- |
| **`ferry` / `ferry-node`** | 必选（核心） | 边缘数据面引擎。负责 L4/L7 监听、协议复用、TLS 终结、插件管线、WAF、多级缓存、Escaper 出口转发；单机模式下同时内置轻量管理 UI、ACME/DDNS 与内存指标看板。 |
| **`ferry-control`** | 集群模式 | 控制面中心（对标 `EdgeAPI`）。管理多集群配置版本、gRPC 配置增量推送、实时指令（清缓存/封 IP）、全局证书与 DNS 调度、节点心跳与健康检查。 |
| **`ferry-admin`** | 集群模式 | 独立 Web 控制台（与单机内嵌 UI 共享同一套前端代码，仅切换 API 后端）。 |
| **`ferry-fw`** | 可选增强 | 权限隔离防火墙守护进程（对标 `firewall-server`）。仅暴露极简 Unix Domain Socket / 本地 HTTP 接口，以特权运行操作 `nftables`/`firewalld`/`ipset`，防止数据面提权风险。 |
| **`ferry-keyless`** | 可选增强 | 无私钥边缘签名服务（对标 `vey-keyless`）。边缘节点仅持有证书公钥，TLS 握手私钥签名请求异步转发至中心安全机房，杜绝边缘节点被攻破导致私钥泄露。 |
| **`ferry-ctl`** | CLI 工具 | 运维命令行：配置校验（`test`）、Nginx/BFE/Caddy/GoEdge 配置迁移导入、路由与条件表达式匹配模拟（`simulate`）、基准测试与平滑重载控制。 |

---

## 3. 核心抽象分层（数据面内部）

为了避免 GoEdge 式的巨石请求函数，同时融合 Nginx 11 阶段与 BFE 的多租户隔离域，Ferry 在数据面内部确立 **五层正交模型**：

```text
Layer 1: Transport & Ingress   ── TCP/UDP/QUIC, TOA/ProxyProtocol 真实IP还原, 单端口协议嗅探, TLS/Keyless/Ticket轮转
Layer 2: Tenant & Routing      ── Host/VIP 映射 Tenant(Product) 隔离域 → 快路径 Radix Tree → 预编译 Condition DSL 路由与染色
Layer 3: Plugin Pipeline       ── 全周期 11 钩子 + 有序可组合插件链 (Auth, WAF, RateLimit/Bandwidth, Rewrite, Mirror, Compress)
Layer 4: Cache & Storage       ── 多级缓存引擎 (Hot Memory -> Disk KV/Blob -> Slice/Range 分片 -> Singleflight -> SWR)
Layer 5: Egress & Escaper      ── 两级 GSLB/SubCluster 调度 + BLACKHOLE 过载保护 + 动态 DNS 连接池 + 代理链/Static/S3/OSS
```

### 关键架构不变量（Invariants）

1. **配置只读快照（Immutable Snapshot + ArcSwap）**：
   运行期数据面线程永不加锁读取配置。任何热更新都会构建完整的新快照（包含预编译正则、Condition AST、路由树、插件实例、证书与 Ticket Key 映射），校验通过后通过 `ArcSwap` 原子切换，老连接继续使用旧快照直至自然结束。
2. **数据面与控制面弱耦合**：
   `ferry-node` 本地持久化最后一份已知有效配置（LKG, Last Known Good）。即便 `ferry-control` 全部失联，边缘节点依然可以正常服务甚至重启自愈。
3. **租户边界默认透明、集群强隔离（借鉴 BFE）**：
   所有路由、可信代理 IP、WAF 策略、限流配额与遥测指标均挂载在 `Tenant` 隔离域下；单机模式自动隐式归入 `default` 租户，零额外心智成本。
4. **统一扩展点与背压安全**：
   所有非传输层业务逻辑必须作为 `Plugin` 或 `Escaper` 实现，禁止在核心调度器中硬编码业务分支；所有 I/O 链路必须具备显式超时与有界内存背压控制（详见 [08. 性能工程、背压流控与核心协议规范](08-performance-reliability-and-protocols.md)）。
