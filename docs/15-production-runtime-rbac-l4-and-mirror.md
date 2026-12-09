# 15. 生产级运行时增强：上游连接池、控制面四角色 RBAC、流量镜像 Shadow Diff、WebSocket、L4 TCP/UDP 与动态压缩

> **核心目标**：补齐 Ferry 面向大规模生产上线的关键基础设施能力，涵盖**高频回源连接池复用**、**控制面三权分立加审计只读 RBAC**、**零延迟多目标流量镜像与主影比对**、**WebSocket 全双工升级**、**L4 TCP/UDP 透明流代理**以及**防缓存污染的动态响应压缩**。

---

## 1. 上游 Keep-Alive 高并发连接池 (`HttpKeepAlivePool`)

位于 `ferry-transport::conn_pool`，由 `ferry-ingress` 与 `ferry-egress` 统一共享：

- **无锁分桶 + LIFO 热连接调度**：外层采用 `DashMap<String, Mutex<VecDeque<IdleConn>>>` 按目标隔离无锁竞争；内层采用 **LIFO（后进先出）** 弹出最近刚使用完的热连接，使尾部冷连接在空闲达到 `60s` 后自然淘汰回收（默认单目标最多驻留 `64` 条空闲连接）。
- **`TCP_NODELAY` 与并发 `FIN` 自愈**：所有入池与新建 Socket 自动开启 `TCP_NODELAY`（消除 Nagle + Delayed ACK 带来的 40ms 尾延迟）；若检出空闲连接发送请求时恰逢上游对端并发关闭连接（`FIN`），网关在内存内自动无感回退至新建 TCP 连接重拨，对客户端 0 报错；若上游响应携带 `Connection: close`，则自动丢弃不入池。
- **Egress 防 DNS 重绑定设计**：在 `ferry-egress` 明文 HTTP 转发链路中，连接池**绝不跳过第 4 步 Anti-SSRF DNS 校验**——每次请求仍先完成域名解析与私网/云元数据 IP 核验，再以核验通过的 `egress://<escaper>:<verified_SocketAddr>` 作为池键检出热连接，兼顾 `0.00ms` 握手复用与 100% 反 SSRF 安全保证。
- **可观测指标**：暴露 `GET /api/conn_pool/stats` 与 Prometheus `ferry_conn_pool_hits_total`、`ferry_conn_pool_misses_total`、`ferry_conn_pool_idle_connections`。

---

## 2. Admin 控制面 (`:9090`) 认证与四角色 RBAC

在生产环境中，`:9090` 承载着一键切换 `Lockdown` 战时封锁态势、清空全站缓存与查看请求黑匣子等高敏能力。Ferry 在 `ferry-proxy::rbac` 中实现了支持 `ArcSwap` 零停机热重载的四角色最小权限网关：

### 2.1 多凭证提取与探针豁免
- **凭证方式**：同时支持 `Authorization: Bearer <token>`、`X-Admin-Token: <token>` 以及 `Authorization: Basic <base64>`（浏览器访问 Dashboard 时自动触发原生 Basic 登录框，既可填 `[admin.users]` 账号密码，也可直接将 API Token 填作密码登录）；支持 `env://` 与 `file://` 外部密钥加载。
- **探针免密豁免**：`GET /ping` 与 `/favicon.svg` 始终免密放行，确保 Docker / Kubernetes `HEALTHCHECK` 无需挂载管理密钥；可通过 `public_metrics = true` 按需向内网 Prometheus 开放 `/metrics`。

### 2.2 四角色权限分离矩阵

| 角色 (`role`) | 适用团队 | 允许的端点与操作 | 严格禁止的操作 (`403 Forbidden`) |
| :--- | :--- | :--- | :--- |
| `admin` | 网关平台管理员 | 全量读写接口、态势切换、缓存 Purge、仿真与指标查看 | 无 |
| `ops` | SRE / 日常运维 | 全部 `GET` 查询 + `POST /api/cache/purge` + 路由/策略仿真 + `DELETE /api/traces` & `/api/mirror/diffs` | **禁止** `POST /api/security/posture`（防日常运维误触战时封锁） |
| `sec` | SOC / 蓝军值班 | 全部 `GET` 查询 + `POST /api/security/posture`（带操作者身份审计日志）+ 仿真 + `DELETE /api/traces` | **禁止** `POST /api/cache/purge`、`DELETE /api/mirror/diffs` |
| `auditor` | 合规与内审专员 | **严格只读**（仅允许 `GET` / `HEAD` 查看 WORM 审计链、指标、黑匣子与拓扑） | **禁止所有 `POST` / `DELETE` 接口** |

---

## 3. 独立流量镜像与零延迟 Shadow Diff (`ferry-mirror`)

独立工作区模块 `ferry-mirror` 支持 Ingress 路由与 Egress 出站策略将线上真实流量**异步零阻塞**复制到一个或多个新版本影子集群（`mirror` / `mirrors = [...]`）：

- **主链路零阻塞保证**：采用有界并发信号量（`max_in_flight`，满载即丢弃影子包并累加 `dropped_overflow`，绝不阻塞主请求或撑爆内存）+ `Condition` DSL 按需采样过滤。
- **影子流量防重放污染净化**：自动注入 `X-Ferry-Mirror: true` 与 `X-Ferry-Original-Host`，支持 `shadow_host_suffix = true`（如 `api.example.com` -> `api-shadow.example.com`）、`strip_headers` 剥离敏感授权头，以及 `max_body_bytes` 大包截断。
- **零延迟异步主影比对（Shadow Diff）**：开启 `compare_response = true` 后，主链路仅在发送响应前通过无锁 `oneshot` 投递 `(status, latency_ms, body_sha256)` 快照（主请求 0 等待），后台任务对比主集群与影子集群的状态码与 Body 哈希，自动将回归差异记录至 `GET /api/mirror/diffs` 与 `ferry_mirror_diff_mismatch_total`。

---

## 4. Ingress WebSocket / HTTP `101 Upgrade` 全双工隧道

`ferry-ingress` 在消费 HTTP 请求体前严格按 RFC 9110 识别 `Connection: Upgrade` + `Upgrade: websocket`（及通用协议升级握手）：
1. 完整经过多租户识别、路由/Condition DSL 匹配、IP ACL / Auth / WAF / 限流插件管线与 `ferry-audit` 准入审计；
2. 向上游建立启用 `with_upgrades()` 的专用连接，透传 `Upgrade`、`Sec-WebSocket-*` 及多跳追踪头；
3. 若上游拒绝升级（如返回 `401`/`403`），按普通 HTTP 响应正常返回；若上游返回 `101 Switching Protocols`，则通过 `hyper::upgrade::on` + `tokio::io::copy_bidirectional` 建立全双工流式透传，并在连接关闭后将双向字节数与 `websocket_tunnel` 耗时写入 `FlightRecorder`。

---

## 5. L4 TCP/UDP 透明四层流代理 (`[streams.*]`)

面向 PostgreSQL / MySQL / Redis / DNS / 自定义物联网协议或 TLS Passthrough 场景，`ferry-transport::l4` 提供了与 HTTP/HTTPS 共享同一进程与监控体系的四层流代理：

- **复用 `UpstreamPool` 与四层 CIDR ACL**：既可直接引用 `[upstreams.<name>]` 共享 SWRR/WLC/Failover 与主动健康检查，也可配置内联 `targets`；连接建立前执行 O(32/128) `allow_cidrs` / `deny_cidrs` 过滤。
- **TCP 出向 `PROXY protocol v1` 真实 IP 注入**：开启 `proxy_protocol_v1 = true` 后，自动在后端 TCP 流首部注入 `PROXY TCP4/TCP6 <src_ip> <dst_ip> <src_port> <dst_port>\r\n`（与 Ferry 入站监听器的 `proxy_protocol = true` 解析器原生配对）。
- **UDP 会话级透明 NAT**：基于 `DashMap<SocketAddr, Arc<UdpNatSession>>` 维护客户端四元组到后端会话 Socket 的双向映射，超过 `idle_timeout_secs` 无流量自动回收句柄与活跃连接计数；通过 `GET /api/streams` 与 `ferry_l4_*` 暴露实时指标。

---

## 6. 全算法动态响应压缩（`Zstd` / `Brotli` / `Gzip`）与防缓存污染设计

`ferry-plugin::compress` 集成了 `zstd`、`brotli` (`br`) 与 `flate2` (`gzip`) 三大标准压缩引擎：

- **RFC 9110 `Accept-Encoding` Q 值协商**：严格解析客户端 `q=` 权重（尊重 `q=0` 禁用声明），在同等最高权重下按服务端配置的 `algorithms` 优先级（默认 `["zstd", "br", "gzip"]`）择优编码。
- **安全边界保护**：自动跳过 `< min_bytes`（默认 256B）小包、已带 `Content-Encoding` 的上游压缩包、非可压缩二进制媒体（图片/音视频/压缩包）以及压缩后体积未缩小的载荷；自动注入 `Vary: Accept-Encoding` 并将强 `ETag` 弱化为 `W/"..."`。
- **先缓存原文、后按客户端动态编码**：在开启 `TieredCache` 的路由上，`IngressServer` 先将上游未压缩原文存入缓存池，随后在本次响应及后续缓存命中（`serve_cached`）时分别按当前客户端的 `Accept-Encoding` 动态压缩——确保 `zstd` 客户端、`gzip` 老客户端与无压缩客户端共享同一份缓存条目而绝不发生跨编码乱码污染。

---

## 7. URI 连续斜杠路径规范化（`merge_slashes` / `slash_mode`）与健康探针规范

### 7.1 为什么网关入口必须处理 `///ping` 或 `/v1//admin`？
当客户端因拼接手误（`$BASE_URL/` + `/ping`）或攻击者蓄意构造多斜杠请求（`///admin`、`///.env`、`////v1/orders`）时，若边缘网关原样放行而后端 Web 框架自动折叠斜杠，会引发 **4 类经典安全与稳定性隐患（Path Desync）**：
1. **鉴权与蜜罐绕过**：`///admin` 绕过网关 `path_exact = "/admin"` 或 `req.path_prefix("/admin")` 鉴权规则落入兜底路由直达后端；
2. **路径级限流绕过**：不断追加 `/` 使 `key = "client_ip+path"` 生成无数新限流桶；
3. **缓存穿透与内存污染**：同一静态/API 资源因多余 `/` 在 `TieredCache` 生成大量重复缓存条目；
4. **开放重定向陷阱**：若把 `///evil.com` 粗暴截断成 `//evil.com` 重定向，浏览器会将其当作协议相对 URL 跳转至外部恶意域名。

### 7.2 快路径零分配折叠与四模式策略（`[listeners.<name>]`）
`ferry_core::merge_consecutive_slashes` 采用快路径设计：99.9% 不含 `"//"` 的正常请求直接返回 `Cow::Borrowed`（**0 堆分配**）；一旦检测到连续 `'/'`，在构造 `RequestContext` **之前**原地折叠为单个 `'/'`（绝不改动 `?query` 参数，且保证首字符为单斜杠 `'/'` 杜绝 `//evil.com` 开放重定向）。

监听器默认开启 `merge_slashes = true`（对标 Nginx `merge_slashes on`），并支持通过 `slash_mode` 切换四种策略（`ferry-ingress` 数据面、`ferry-ctl simulate` 与 Admin `:9090` RBAC 鉴权入口同步生效）：

| 配置项 (`slash_mode`) | 对 `GET ///ping?k=a//b` 的行为 | 适用场景 |
| :--- | :--- | :--- |
| **`"merge"`（默认，`merge_slashes = true`）** | 入口静默规范化为 `/ping?k=a//b`，路由、DSL、WAF、蜜罐、限流、缓存与回源全程看到统一的 `/ping` | 绝大多数 API 网关、AI 网关与 Web 反向代理推荐默认项 |
| **`"redirect"`** | 返回 `308 Permanent Redirect`（`Location: /ping?k=a//b`，原因码 `ING_SLASH_REDIRECT`） | 强调规范 URL 唯一性的静态前端/SEO 站点 |
| **`"reject"`** | 直接拦截返回 `400 Bad Request`（原因码 `ING_MALFORMED_PATH`） | 零容忍的高敏内部专用接口 |
| **`"preserve"`（或 `merge_slashes = false`）** | 完全保留原始 `"///ping"` 匹配与回源 | 仅用于路径中内嵌未编码 URL（如 `/fetch/https://...`）的特殊代理路由 |

### 7.3 `/ping` 健康探针响应规范
Admin 控制面（`GET :9090/ping`，包括 `///ping`）与默认健康探针路由统一返回带末尾换行符的纯文本：
- **正常服务态（`Serving`）**：`HTTP 200 OK` $\rightarrow$ `"pong\n"`（终端直接 `curl` 输出整洁，不与 Shell 提示符粘连）；
- **优雅摘流态（`Draining`，`drain_healthcheck_503 = true`）**：`HTTP 503 Service Unavailable` $\rightarrow$ `"draining\n"`（通知上游 SLB / Kubernetes Readiness 探针立即停止派发新连接，同时保持存量长连接平滑排空）。
