# 05. 控制面、配置与可观测性设计

为了兼顾 **Pingap / Gately 的零门槛本地声明式配置** 与 **GoEdge 的大规模集群管控能力**，Ferry 将“配置模型（Schema）”与“配置存储/分发机制（Storage & Control Plane）”彻底解耦。

> [!NOTE]
> **当前实现对照说明**：本文档保留架构初版设计脉络。在 `v0.1.0`+ 实际落地配置中，Ingress 与 Egress 已按双域对称显式拆分（入站上游规范为 `[ingress.upstreams.*]`，缓存直接挂载于路由 `cache = { storage = ... }`，静态/本地 PKI 证书见 `[tls]` 与 `[certificates.*]`）；集群控制面 `ferry-control`、ACME 与多云 DDNS 属于 Phase 4 集群演进路线图。最新生产可用配置字段请以 [Ingress 配置参考](reference/ingress-config.md)、[Egress 配置参考](reference/egress-config.md) 与 [公共底座配置参考](reference/config-and-dsl.md) 为准。

---

## 1. 统一声明式配置模型（FerryConfig）

无论来自本地 TOML 文件、etcd 还是中心 `ferry-control` 下发的 Protobuf 快照，最终在数据面都反序列化为同一套强类型配置树：

```toml
[basic]
name = "edge-hk-01"
mode = "standalone"           # standalone | cluster
threads = 0                   # 0 = auto detect CPU cores
graceful_shutdown = "30s"
firewall_socket = "/run/ferry/fw.sock"

# 1. 入口监听与单端口协议复用
[listeners.https_443]
addr = "0.0.0.0:443"
protocols = ["http1", "http2", "http3", "tls_mux"]
ssl_reject_handshake = true   # 防扫源：未知 SNI 直接拒绝握手
proxy_protocol = false
toa = true                    # Linux TOA 真实 IP 还原

# 2. 租户隔离域（可选：单机省略时自动归入内置 default 租户）
[tenants.commerce]
hosts = ["api.example.com", "*.shop.example.com"]
trusted_proxies = ["10.0.0.0/8", "173.245.48.0/20"]
max_conns = 50000

# 3. 站点 / 路由匹配（快路径 Prefix + 可选 Condition DSL + 缓冲/镜像/重试治理）
[routes.api_gateway]
listener = "https_443"
tenant = "commerce"
hosts = ["api.example.com"]
path_prefix = "/v1/"
condition = 'req.header("X-Canary") != "true"' # 高级条件表达式（可选）
buffering = "buffered"        # buffered | streaming (SSE / AI LLM 场景切 streaming)
plugins = ["ip_acl", "waf_crs", "rate_limit", "jwt_auth", "cache_api"]
escaper = "upstream_api_pool"
mirror = { escaper = "shadow_canary_pool", sample_rate = 0.05 }

# 4. 出口（Escaper）：支持两级 SubCluster/GSLB、BLACKHOLE 泄载、动态 DNS 与安全重试
[escapers.upstream_api_pool]
type = "upstream_pool"
lb = "wlc"
slow_start = "30s"
retry = { max_tries = 2, budget_ratio = 0.2, on = ["connect_error", "timeout", "http_502", "http_503"] }
health_check = { path = "/healthz", interval = "5s", timeout = "2s" }

[escapers.upstream_api_pool.gslb]
idc_bj = 70
idc_sh = 25
BLACKHOLE = 5                 # 过载保护虚拟黑洞（平时为 0，洪峰/应急可实时调权泄载）

[escapers.upstream_api_pool.subclusters.idc_bj]
targets = [
  { addr = "10.0.1.10:8080", weight = 10 },
  { addr = "10.0.1.11:8080", weight = 10 },
]

[escapers.upstream_api_pool.subclusters.idc_sh]
targets = [
  { addr = "10.1.1.10:8080", weight = 10 },
]

# 5. 可复用插件实例
[plugins.waf_crs]
category = "waf"
mode = "block"                # block | challenge | log_only
crs_profile = "owasp-crs-v4"
auto_ban_ttl = "10m"

[plugins.cache_api]
category = "cache"
storage = "tier_default"
ttl = "60s"
stale_while_revalidate = "30s"
coalesce = true

# 6. 缓存存储与证书
[storages.tier_default]
memory_max = "512MB"
disk_dir = "/var/cache/ferry"
disk_max = "50GB"
index_engine = "kv"

[certificates.example_com]
domains = ["example.com", "*.example.com"]
acme_provider = "letsencrypt"
challenge = "dns-01"
dns_profile = "cloudflare_main"
```

### 密钥与敏感配置安全引用
借鉴 Pingap 与 Kubernetes 设计，任何密码、API Token、私钥均支持外部引用语法，禁止明文泄露进版本库：
- `env://CLOUDFLARE_API_TOKEN`
- `file:///run/secrets/db_password`
- `keyless://keyless.internal:2407/cert-id`

---

## 2. 多后端配置存储抽象（ConfigStore）

```rust
#[async_trait]
pub trait ConfigStore: Send + Sync {
    async fn load_snapshot(&self) -> Result<FerryConfig>;
    async fn watch_changes(&self) -> Result<BoxStream<'static, ConfigEvent>>;
    async fn save_change(&self, patch: ConfigPatch) -> Result<Version>;
}
```

基于统一 Trait，平滑覆盖三种演进阶段：
1. **Local File Store（单机默认）**：监听目录内 TOML/YAML 文件变更（支持拆分为 `routes/*.toml`、`plugins/*.toml`、`escapers/*.toml`），零依赖、天然适配 GitOps。
2. **Distributed KV Store（中小集群）**：直接对接 **etcd** 或 Consul，实现无中心状态的多节点共享配置与秒级 Watch 同步（对标 Pingap）。
3. **Control Plane Store（大规模 CDN 集群）**：对接 **`ferry-control`** 的 gRPC 控制流，支持多租户、RBAC、灰度发布、地域集群差异化配置与本地 LKG（Last Known Good）缓存兜底（对标 GoEdge）。

---

## 3. 集群控制面设计（`ferry-control`）

借鉴 GoEdge `EdgeAPI` + `EdgeCommon` 的成熟经验，同时做轻量化与现代化改进：

### 3.1 统一契约层（Protobuf + gRPC）
所有控制面与数据面通信均定义在 `proto/` 中：
- **配置同步流（Config Stream）**：基于版本号（Revision）的增量拉取/推送（类似 Envoy xDS / GoEdge NodeTask），避免全量配置反复序列化传输。
- **实时指令流（Command Stream）**：控制面经双向流即时下发高优指令：
  - 缓存立即清理 / URL 预热
  - 全网恶意 IP 联动封禁 / 解封
  - 节点配置预检、平滑重载或诊断抓包
- **心跳与状态流（Telemetry Stream）**：节点定时上报 CPU/内存/网卡流量、活跃连接数、缓存命中率、WAF 拦截统计及健康检查结果。

### 3.2 后台自动化任务引擎
- **ACME 证书调度器**：集群模式下由控制面统一执行 DNS-01/HTTP-01 申请与续期，避免多台边缘节点争抢签发限额；签发完成后加密下发（或注册到 `ferry-keyless`）。
- **多云 DNS & DDNS 引擎**（融合 GoEdge + Gately）：统一适配 Cloudflare、阿里云、腾讯云 DNSPod、Route53、火山引擎等 30+ 厂商，支持：
  - 单机场景：动态公网 IPv4/IPv6 自动 DDNS 更新。
  - 集群场景：基于节点健康检查自动摘除故障节点 A/AAAA 记录、按线路/地域智能解析。

---

## 4. 内嵌 Web UI 与双轨可观测性（借鉴 Pingap & Gately）

### 4.1 同一套前端，两种宿主
- **Standalone 模式**：前端静态资源编译嵌入 `ferry` 二进制，访问本地管理端口即可可视化编辑路由、WAF、证书、查看实时日志与配置变更 Diff。
- **Cluster 模式**：部署独立的 `ferry-admin` 连接 `ferry-control`，复用同一套页面组件，并解锁集群管理、多租户、审计日志与全局调度视图。
- **配置迁移与诊断工具**：内置路由与 Condition DSL 匹配模拟器（输入 URL/Header/IP 实时展示命中的 Tenant、Route、Tag、Plugin 链与 SubCluster/Escaper）以及 **Nginx / BFE / Caddy / GoEdge 配置一键导入器**（附不支持指令迁移清单报告）。

### 4.2 存量网关配置映射参考（Nginx / BFE / GoEdge → Ferry）

| 源系统概念 | Nginx | BFE | GoEdge | Ferry 对应抽象 |
| :--- | :--- | :--- | :--- | :--- |
| **租户/隔离域** | `server`（弱隔离） | `Product` + `HostTable`/`VipTable` | `User` / `Cluster` | `tenants.*`（单机隐式 `default`） |
| **路由匹配** | `location` + `map`/`if` | `BasicRoute` + `AdvancedRoute(Condition)` | `Server` + `HTTPLocation` | `routes.*`（Radix + `condition` DSL） |
| **后端与调度** | `upstream` + `server` | `Cluster` → `SubCluster` + `gslb.data` + `BLACKHOLE` | `ReverseProxy` + `Origin` | `escapers.*`（支持扁平 `targets` 或两级 `subclusters`/`gslb`） |
| **中间件与安全** | `limit_req`/`limit_rate`/`auth_request`/`mirror` | `mod_block`/`mod_tag`/`mod_header`/`mod_trust_clientip` | `HTTPFirewallPolicy` / `HTTPCachePolicy` | `plugins.*` 有序管线 + `route.mirror`/`buffering` |

### 4.3 双轨可观测性
1. **零外部依赖内置看板（开箱即用，对标 Pingap）**：
   - 数据面内置低开销无锁 RingBuffer，保留最近 15 分钟 / 1 小时秒级指标（QPS、带宽、2xx/4xx/5xx 分布、P50/P95/P99 延迟、WAF 拦截数、缓存命中率）以及最近 500 条 5xx / WAF 拦截明细。
   - 不装 Prometheus / Grafana 也能立刻排障。
2. **企业级遥测导出（集群可扩展）**：
   - **Metrics**：原生 `/metrics`（Prometheus）与 OpenTelemetry Push / StatsD 导出。
   - **Access Logs**：高性能异步批量管道（借鉴 GoEdge `http_access_log_queue`），支持结构化 JSON、本地轮转文件、ClickHouse、Loki、Syslog、Kafka，支持采样与脱敏。
   - **Tracing**：支持 W3C TraceContext 透传与 OpenTelemetry 链路采样。
