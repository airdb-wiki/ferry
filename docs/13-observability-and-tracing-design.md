# 13. 全链路可观测性与深度排障架构设计（Ingress & Egress Flight Recorder）

> **核心目标**：解决边缘网关在 **Ingress（入站反代/CDN/WAF）** 与 **Egress（出站正向代理/隧道/多跳）** 场景下“链路长、决策点多、加密隧道不可见、排障全靠盲猜翻日志”的痛点，让任意一次异常、慢请求或策略误判都能在 **10 秒内精确定位到具体阶段、具体规则与具体根因**。

> [!NOTE]
> **代码落地对照说明**：本文档为 `crates/ferry-trace` 的架构设计原稿。在 `v0.1.0`+ 实际落地实现中：
> - 第 8 节草案中的 `[observability.*]` 配置块已精简收敛为顶层 **`[trace]`**（字段：`max_entries`、`slow_threshold_ms`、`max_hops`、`trusted_cidrs`、`hmac_secret`，详见 [公共底座配置参考](reference/config-and-dsl.md)）；
> - Live Tap 落地为无状态流式接口 **`GET /api/traces/tap`**（NDJSON）与 **`ferry-ctl tap`**（参数 `--status-min`、`--direction`、`--host`、`--reason`、`--ttl-secs`）；
> - 运维诊断 CLI 落地为 `ferry-ctl trace`、`ferry-ctl trace-token`、`ferry-ctl tap`、`ferry-ctl drill`、`ferry-ctl conn`、`ferry-ctl fp` 与 `ferry-ctl cert`（第 7 节中的 `ferry-ctl probe` 与 `ferry-ctl doctor` **尚未实现**）；双域最新全量状态码与阶段表请直接查阅 **[Ingress 状态码手册 (`ING_*`)](reference/ingress-stages-and-reason-codes.md)** 与 **[Egress 状态码手册 (`EGR_*`)](reference/egress-stages-and-reason-codes.md)**。

---

## 1. 为什么网关链路排查如此困难？

在 Ferry 的双域架构中，一条请求从进入监听端口到最终返回，中间横跨十余个决策点与网络跳点：

- **Ingress 链路盲区**：
  - 真实 IP 还原错了（Proxy Protocol / `X-Forwarded-For` 未命中 `trusted_proxies`），导致后续 Geo 国家路由、IP ACL、限流、WAF 全部偏离预期；
  - 多条路由共存（Tenant / Host / Path / Country / Region / User / Group / Condition DSL），难以一眼看清“为什么没走 A 路由而走了 B 路由”；
  - 插件管线串联（Auth / WAF / Honeypot / RateLimit / Rewrite / Headers / Cache / Singleflight / `ferry-audit` ICAP），出现 `403` / `429` / `503` 时不知是谁短路的；
  - GSLB 两级调度（`SubCluster` + `BLACKHOLE` + 重试 + Fallback），偶发慢请求或 502 不知道是哪次重试、哪个实例建连超时，还是误配了 `buffered` 拖慢了 SSE 流式输出。
- **Egress 链路盲区**：
  - HTTPS `CONNECT` 走加密隧道，客户端往往只看到 `curl: (56) Received HTTP code 403/502 from proxy`，无法判断是 Proxy-Auth 失败、Policy 域名/端口/国家/用户未命中、DNS 解析失败、**Anti-SSRF 拦截了 DNS 解析出的私网 IP**、还是多跳 `ProxyChain` 父级代理拒绝；
  - 宿主机 `tcpdump` 既看不到 TLS 明文，在生产容器/最小镜像（`airdb/rustbox`）环境下也通常无特权执行。

### 设计原则
1. **热路径零负担**：正常快请求（2xx）绝不序列化大 JSON、不写磁盘、不抢全局锁；只有异常、慢请求、拦截或显式染色请求才冻结记录完整现场。
2. **Ingress 与 Egress 统一诊断模型**：共用一套 `RequestTrace` 黑匣子结构、一套结构化死因码、一套 Admin API 与一套 CLI/Dashboard 交互。
3. **默认安全、防信息泄露**：对外公网绝不暴露内部上游 IP、路由拓扑或密钥；详细诊断仅在鉴权染色或受控内网 Admin 面可见，且强制复用 `ferry-audit` 的 PII 脱敏逻辑。
4. **拥抱开放标准**：原生支持 **RFC 9209 `Proxy-Status`**、**W3C `Server-Timing`** 与 **W3C `traceparent`（OpenTelemetry）**，让 `curl -v`、浏览器 DevTools 与企业 APM 系统无缝联动。

---

## 2. 总体排障与可观测架构（五层协同）

```mermaid
flowchart TB
    subgraph DataPlane["数据面热路径 (ferry-ingress / ferry-egress)"]
        REQ["进入请求<br/>生成/继承 X-Request-Id & traceparent"]
        REC["轻量阶段计时器 (RequestTimeline)<br/>栈上小数组 · 纳秒级打点 · 零锁"]
        HDR["标准化响应头注入<br/>RFC 9209 Proxy-Status · W3C Server-Timing"]
    end

    subgraph Trigger["智能触发器 (Smart Sampler)"]
        T1["4xx / 5xx 错误"]
        T2["安全/策略拦截<br/>WAF / ACL / Honeypot / SSRF / ICAP"]
        T3["慢请求 (>500ms) / 发生重试 / Fallback"]
        T4["单请求 X 光染色<br/>HMAC X-Ferry-Trace"]
        T5["临时 Live Tap 规则<br/>Condition DSL + TTL 熔断"]
    end

    subgraph Store["内存黑匣子 & 流式总线 (ferry-observability)"]
        FR["FlightRecorder 环形缓冲<br/>有界容量 (如 500 条 / 32MB)<br/>Request-ID O(1) 索引 + 自动脱敏"]
        SSE["Live Tap SSE Broker<br/>按条件实时推送匹配现场"]
        OTLP["异步 OTLP 导出器 (可选)<br/>对接 Jaeger / Tempo / Datadog"]
    end

    subgraph UX["多端诊断入口"]
        UI["Dashboard 黑匣子瀑布图<br/>Ingress / Egress 双域筛选 + Diff 对比"]
        CLI["ferry-ctl 排障四板斧<br/>trace | probe | tap | doctor"]
        DEV["curl -v / Chrome DevTools<br/>原生渲染 Server-Timing & Proxy-Status"]
    end

    REQ --> REC --> HDR --> DEV
    REC --> Trigger
    T1 & T2 & T3 & T4 --> FR
    T5 --> SSE
    FR --> UI
    FR --> CLI
    FR -. "异步批导" .-> OTLP
    SSE --> UI
    SSE --> CLI
```

---

## 3. 核心数据模型：全生命周期黑匣子（`FlightRecorder`）

### 3.1 统一轨迹结构设计（`ferry-core` / `ferry-trace`）

在 `RequestContext` 上挂载轻量 `RequestTimeline`，请求结束时若触发采样条件，则冻结为不可变的 `RequestTrace` 并推入有界内存黑匣子（`FlightRecorder`）：

```rust
pub struct RequestTrace {
    pub request_id: String,
    pub traceparent: Option<String>,       // W3C Trace Context (00-<trace_id>-<span_id>-01)
    pub timestamp_utc: String,
    pub direction: TrafficDirection,       // Ingress | Egress
    pub listener: String,
    pub client_ip: String,
    pub ip_source: String,                 // Direct | ProxyProtocol | XForwardedFor | TrustedHeader
    pub geo: GeoInfo,                      // country / region / asn
    pub auth_user: Option<String>,
    pub auth_groups: Vec<String>,
    pub method: String,
    pub scheme: String,
    pub host: String,
    pub path: String,
    pub status: u16,
    pub total_ms: f64,
    pub bytes_in: u64,
    pub bytes_out: u64,
    pub reason_code: String,               // 标准化死因码，如 "OK" / "EGR_SSRF_PRIVATE_IP"
    pub reason_detail: Option<String>,
    pub tags: Vec<String>,                 // 如 ["canary:v2", "attacker:deceived"]
    pub trigger_reasons: Vec<String>,      // 如 ["status>=400", "slow>500ms", "xray_header"]

    /// 按时间先后记录的全阶段瀑布流（纳秒级精度，输出为 ms）
    pub stages: Vec<StageSpan>,
    /// 路由 / 策略逐条评估轨迹（含为什么跳过前面规则的精确原因）
    pub match_trace: Vec<TraceStep>,
    /// Ingress / Egress 专属上下文快照
    pub domain_detail: DomainTraceDetail,
    /// 自动脱敏后的请求/响应关键头（支持查看 Rewrite/Headers 插件改写前后 Diff）
    pub redacted_req_headers: BTreeMap<String, String>,
    pub redacted_resp_headers: BTreeMap<String, String>,
}

pub struct StageSpan {
    pub name: &'static str,                // 阶段名，如 "dns_resolve" / "plugin:waf_crs"
    pub start_offset_ms: f64,              // 相对请求到达时刻的偏移
    pub duration_ms: f64,                  // 本阶段耗时
    pub outcome: StageOutcome,             // Ok | ShortCircuit | Retried | Error | Skipped
    pub detail: Option<String>,            // 关键决策摘要（如命中的 WAF 规则 ID、解析出的 IP）
}

pub enum DomainTraceDetail {
    Ingress {
        tenant: String,
        route: Option<String>,
        upstream: Option<String>,
        subcluster: Option<String>,
        buffering: String,                 // buffered | streaming
        cache_status: String,              // BYPASS | HIT | MISS | STALE | COALESCE_WAIT
        audit_verdict: String,
        attempts: Vec<UpstreamAttempt>,    // 每次尝试的目标地址、建连耗时、TTFB、状态/错误
        mirrored_to: Option<String>,
        fallback_used: bool,
    },
    Egress {
        policy: Option<String>,
        escaper: Option<String>,
        escaper_kind: Option<String>,      // direct | proxy_chain | deny
        dst_host: String,
        dst_port: u16,
        dns_resolved_ips: Vec<String>,     // DNS 返回的全部 IP（排查 DNS 劫持/反 SSRF 关键）
        ssrf_checked: bool,
        ssrf_blocked_ip: Option<String>,
        dialed_addr: Option<String>,       // 实际建连的 IP:Port 或父代理地址
        tunnel_mode: bool,                 // true = HTTP CONNECT 隧道; false = Plain HTTP
    },
}
```

### 3.2 双域标准阶段切分表

#### Ingress 10 阶段瀑布流

| 序号 | 阶段名 (`StageSpan.name`) | 采集的关键诊断信息 |
| :---: | :--- | :--- |
| 1 | `tls_handshake` | TLS 版本、SNI、ALPN、是否因未知 SNI 触发 `ssl_reject_handshake` |
| 2 | `client_identity` | `peer_ip → real_ip` 来源（`ProxyProtocol`/`XFF`/`Direct`）、`GeoInfo`、信任头用户/组 |
| 3 | `route_match` | 命中 Tenant、命中 Route、前序跳过规则数（X 光模式下保留完整 `TraceStep`） |
| 4 | `plugin:<name>` | 每个插件独立一条 Span：动作（`Continue`/`ShortCircuit`/`Error`）、WAF 异常分与命中规则 ID、限流剩余配额 |
| 5 | `cache_lookup` | `HIT`/`MISS`/`STALE`、是否进入 `Singleflight` 等待 Leader 及等待耗时 |
| 6 | `audit_upstream` | `ferry-audit` 入源审计、ICAP `REQMOD` 耗时与裁决（`Allow`/`Block`/`FailOpen`/`FailClosed`） |
| 7 | `upstream_pick` | GSLB 选中的 `SubCluster`（或 `BLACKHOLE` 熔断）、LB 算法选中的具体实例 |
| 8 | `upstream_connect` | TCP/TLS 建连耗时；发生重试时按 `attempt#1`, `attempt#2` 逐次展开 |
| 9 | `upstream_ttfb` | 首字节等待耗时（区分“上游算得慢”还是“网络建连慢”） |
| 10 | `response_transfer` | 响应体传输耗时、字节数、缓冲模式（`buffered`/`streaming`）、是否触发 `fallback` |

#### Egress 8 阶段瀑布流

| 序号 | 阶段名 (`StageSpan.name`) | 采集的关键诊断信息 |
| :---: | :--- | :--- |
| 1 | `parse_target` | 区分 `CONNECT` 隧道或 Plain HTTP；规范化后的 `dst_host`（含 IPv6 去括号）与 `dst_port` |
| 2 | `proxy_auth` | Proxy-Auth 鉴权结果、解析出的 `auth_user` 与 `auth_groups` |
| 3 | `policy_match` | 命中/拒绝的 Egress Policy、域名/端口/国家/用户/Condition DSL 评估轨迹 |
| 4 | `plugin:<name>` | 共享插件管线（如 `ip_acl`、`rate_limit`）执行耗时与结果 |
| 5 | `dns_resolve` | DNS 查询耗时与**解析出的全部 IPv4/IPv6 地址列表** |
| 6 | `anti_ssrf` | 对每个解析 IP 的私网/元数据校验结果，若拦截则标明具体命中的违禁 IP |
| 7 | `escaper_dial` | `Direct`（含 `bind_ip`）TCP 建连耗时；或 `ProxyChain` 连接父代理 + `CONNECT` 握手状态码与耗时 |
| 8 | `tunnel_relay` / `http_forward` | 双向拷贝总时长、`bytes_in` / `bytes_out`、`ferry-audit` 出站统计记账状态 |

### 3.3 内存有界与零开销保证

- **热路径开销**：每阶段仅记录 `Instant::elapsed()` 整数微秒偏移，固定容量 `Vec::with_capacity(12)`；正常 2xx 快请求在函数返回前直接丢弃，**不进锁、不分配 JSON、不写任何 IO**。
- **黑匣子存储**：`FlightRecorder` 内部使用 `parking_lot::RwLock<VecDeque<Arc<RequestTrace>>>` + `HashMap<String, Arc<RequestTrace>>`，严格限制条数（默认 `max_entries = 500`）与总内存估算上限（默认 `32 MiB`），满时 FIFO 淘汰最老记录，杜绝 OOM。

---

## 4. 标准化死因分类体系与协议头规范

### 4.1 标准化错误码目录（Ingress & Egress 全覆盖）

所有非正常放行路径必须赋值唯一、可检索的 `reason_code`，杜绝模糊的 `"forbidden"` 或 `"bad gateway"`：

| 错误码 (`reason_code`) | 域 | HTTP 状态 | RFC 9209 `error` | 典型根因与排障指向 |
| :--- | :---: | :---: | :--- | :--- |
| `ING_NO_ROUTE` | Ingress | `404` | `destination_not_found` | Host/Path/Country/User/Condition 未命中任何 Route |
| `ING_IP_ACL_DENY` | Ingress | `403` | `access_denied` | 命中 `ip_acl` 黑名单或不在白名单 |
| `ING_AUTH_FAILED` | Ingress | `401/403` | `access_denied` | Basic / Bearer / JWT HS256 验签或过期失败 |
| `ING_RATE_LIMITED` | Ingress | `429` | `limit_exceeded` | 触发 TokenBucket / GCRA / SlidingWindow / `max_conns` |
| `ING_WAF_BLOCK` | Ingress | `403` | `access_denied` | OWASP CRS 异常分超阈或已进入临时封禁表 |
| `ING_WAF_CHALLENGE` | Ingress | `429` | `access_denied` | 触发 JS 人机挑战（未携带有效 `__ferry_chal`） |
| `ING_HONEYPOT_TRAPPED` | Ingress | `200` | *(不输出)* | 命中欺骗蜜罐路径，返回金丝雀诱饵并已打标 `attacker:deceived` |
| `ING_AUDIT_ICAP_BLOCK` | Ingress | `403` | `access_denied` | 外部 ICAP `REQMOD` 合规审查拒绝 |
| `ING_AUDIT_ICAP_FAIL_CLOSED` | Ingress | `503` | `proxy_internal_error` | ICAP 服务不可达且处于 `fail_closed`（或战时态势自动升级） |
| `ING_UPSTREAM_BLACKHOLE` | Ingress | `503` | `destination_unavailable` | GSLB 主动命中 `BLACKHOLE` 过载保护 |
| `ING_UPSTREAM_NO_HEALTHY` | Ingress | `503` | `destination_unavailable` | SubCluster 内所有后端实例探活失败或处于被动熔断 |
| `ING_UPSTREAM_CONNECT_ERR` | Ingress | `502` | `connection_refused` | 回源 TCP 建连被拒或网络不可达 |
| `ING_UPSTREAM_TIMEOUT` | Ingress | `504` | `connection_timeout` | 回源建连、首字节（TTFB）或读超时 |
| `ING_PROXY_LOOP` | Ingress | `508` | `proxy_loop_detected` | 多层 Ingress 转发成环（`X-Ferry-Via` 包含自身 `node_id` 或超过 `max_hops`） |
| `EGR_BAD_TARGET` | Egress | `400` | `http_request_error` | 无法从请求行或 `Host` 头提取合法目标 `host:port` |
| `EGR_AUTH_407` | Egress | `407` | `proxy_authentication_required` | 缺少或错误的 `Proxy-Authorization` 凭据 |
| `EGR_POLICY_DENY_DOMAIN` | Egress | `403` | `access_denied` | 目标命中策略 `deny_domains` 黑名单 |
| `EGR_POLICY_NO_MATCH` | Egress | `403` | `access_denied` | 目标域名/端口/国家/用户未命中任何允许策略 |
| `EGR_ESCAPER_DENY` | Egress | `403` | `access_denied` | 命中的 Escaper 类型为显式 `Deny` |
| `EGR_DNS_FAILED` | Egress | `502` | `dns_error` | 目标域名 DNS 解析失败（NXDOMAIN / SERVFAIL / 超时） |
| `EGR_SSRF_PRIVATE_IP` | Egress | `403` | `destination_ip_prohibited` | 目标字面量或 DNS 解析结果包含私网/环回/`169.254.169.254` |
| `EGR_DIAL_CONNECT_ERR` | Egress | `502` | `connection_refused` | `Direct` 出口直连目标被拒或 `bind_ip` 不可用 |
| `EGR_DIAL_TIMEOUT` | Egress | `504` | `connection_timeout` | `Direct` 或 `ProxyChain` 建连超时 |
| `EGR_CHAIN_PARENT_REJECT` | Egress | `502` | `http_response_error` | 多跳 `ProxyChain` 父代理拒绝 `CONNECT`（如返回 407/403，完整保留父跳 `Proxy-Status`） |
| `EGR_PROXY_LOOP` | Egress | `508` | `proxy_loop_detected` | 多跳 `ProxyChain` 成环（`X-Ferry-Via` 包含自身 `node_id` 或超过 `max_hops`） |

### 4.2 RFC 9209 `Proxy-Status` 响应头规范

在所有网关生成的错误响应（含 Egress `CONNECT` 拒绝）中自动注入标准 **`Proxy-Status`** 头，并区分**外部安全视图**与**内部详细视图**：

- **默认公网模式（Level `0` · 防拓扑泄露）**：
  - 正常 `2xx` / `3xx` 响应：**仅返回 `x-request-id`**，不输出 `Proxy-Status`、`x-powered-by`、`x-served-subcluster` 或空 `x-ferry-tags`，实现零机房/子集群拓扑泄露。
  - 发生错误或拦截（`>= 400`）：返回脱敏 `Safe` 视图（屏蔽真实 `node_id`、多跳链路与内部 `next-hop`）：
    ```http
    HTTP/1.1 403 Forbidden
    X-Request-Id: req-01J9X8K2M4
    Proxy-Status: ferry; error=destination_ip_prohibited; details="EGR_SSRF_PRIVATE_IP (req-01J9X8K2M4)"
    ```
- **已鉴权 X 光透视模式（Level `1`~`3` · `Verbose` 模式）**：
  - **正常 `200 OK` 亦显式附带 `next-hop="..."`**（一眼识别命中了 `direct:ping`、`cache:HIT`、`static_fs:...` 还是具体上游实例 `172.28.0.11:8080`）：
    ```http
    HTTP/1.1 200 OK
    X-Request-Id: f9d7b3e3-abe9-408d-982b-d3a2411857ca
    X-Trace-Id: 4bf92f3577b34da6a3ce929d0e0e4736
    Proxy-Status: ferry-docker-edge; next-hop="direct:ping"; received-status=200
    ```
  - **异常响应**：完整保留多跳链路、真实 `node_id`、`next-hop` 与详细死因：
    ```http
    HTTP/1.1 504 Gateway Timeout
    X-Request-Id: req-01J9X8K9P1
    X-Trace-Id: 4bf92f3577b34da6a3ce929d0e0e4736
    Proxy-Status: ferry-docker-edge; error=connection_timeout; next-hop="10.20.1.8:8080"; details="ING_UPSTREAM_TIMEOUT: attempt 2/2 after 3001ms"
    ```

### 4.3 W3C `Server-Timing` 响应头规范

当开启 X 光染色（`X-Ferry-Trace >= 1`）时，自动按 W3C 规范输出各阶段耗时（入口时钟起点与首阶段严格对齐，保证串行阶段 `sum(stages) <= total`）：

- **Level `1`（精简计时模式，无冗长 `;desc`，适合日常 `curl -v` 一眼扫读）**：
  ```http
  Server-Timing: ferry-edge.client_identity;dur=0.04, ferry-edge.route_match;dur=0.01, ferry-edge.upstream_ttfb;dur=12.40, ferry-edge.total;dur=12.48
  ```
- **Level `2` / `3`（附带 `;desc="..."` 阶段决策注解，Chrome DevTools Timing 面板可直接悬停查看）**：
  ```http
  Server-Timing: ferry-edge.client_identity;dur=0.04;desc="ip=10.0.1.5 src=Direct country=CN", ferry-edge.route_match;dur=0.01;desc="orders_v1 -> api_pool", ferry-edge.upstream_ttfb;dur=12.40;desc="10.20.1.8:8080 (idc_bj) reused=true -> 200", ferry-edge.total;dur=12.48
  ```

前端开发或 SRE 直接在 Chrome DevTools → Network → Timing 标签页中即可看到图形化时间轴，**无需登录任何监控系统**。

### 4.4 W3C `traceparent` 分布式链路串联

- 若上游请求已携带合法 `traceparent: 00-<trace_id>-<parent_id>-<flags>`，Ferry 自动继承 `<trace_id>` 并生成本跳 `<span_id>`，同时透传给 Upstream 后端；
- 若未携带，则自动生成新的 128-bit `trace_id` 注入到回源请求头（并在 `X-Ferry-Trace >= 1` 的响应头中回显 **`x-trace-id`**），使 **客户端 → 多级 Ferry 网关 → 业务微服务** 在 `ferry-ctl trace <trace_id>` 与 Jaeger / Tempo / Datadog 中天然串成同一棵调用树。

---

## 5. 单请求“分级 X 光透视模式”（Progressive Tiered `X-Ferry-Trace: 0..4`）

为彻底杜绝“为了查一个偶发 Bug 而把全节点日志改成 DEBUG”，同时避免“每次加 `X-Ferry-Trace` 都吐出一整屏响应头干扰阅读”，Ferry 采用类似 `ssh -v` / `-vv` / `-vvv` 的 **五级渐进式诊断输出等级（Level `0` → `1` → `2` → `3` → `4`）**：**数值越大，透视层级越深**。

### 5.1 五级响应头渐进矩阵（Level `0` ~ `4`）

| 等级 | 触发头（内网信任 CIDR / 公网 HMAC 签名） | 输出的诊断响应头集合 | 核心排障定位目标 |
| :---: | :--- | :--- | :--- |
| **`0`**<br/>*(默认公网)* | 未携带、`0`/`false`、或非信任公网 IP 明文头被拒 | • **正常 `2xx`/`3xx`**：仅 `x-request-id`（零拓扑泄露）<br/>• **异常 `>= 400`**：`x-request-id` + 脱敏 `Safe` `proxy-status` | 生产日常公网流量，彻底隐藏内部节点名、子集群与路由结构 |
| **`1`**<br/>*(耗时与跳点)* | `X-Ferry-Trace: 1`（或 `true`）<br/>签名：`ts=<ts>;sig=<hex>` | 仅 **4 个精简标准头**（+ 录制进 `FlightRecorder`）：<br/>• `x-request-id`<br/>• **`x-trace-id`**（32 位全局关联 Trace ID）<br/>• **`proxy-status`**（`Verbose`，含 `200 OK` 下的 `next-hop="..."`）<br/>• **`server-timing`**（精简 `dur` 耗时，不含 `;desc`） | 日常 90% 耗时拆账、一眼确认多跳级联路径与实际目标 `next-hop` |
| **`2`**<br/>*(选路与连接池)* | `X-Ferry-Trace: 2`<br/>签名：`lvl=2;ts=<ts>;sig=<hex>` | 包含 **Level `1` 全部**，并新增：<br/>• `server-timing` 各阶段附带 **`;desc="..."` 阶段明细**<br/>• **`x-ferry-diag`** 单行选路/上游/连接池/缓存决策摘要：<br/>  - **Ingress**: `hop=<h> tenant=<t> route=<r> upstream=<u> sub=<s> conn=<reused\|new\|none> tries=<n> cache=<c> mode=<buffered\|streaming> tags=<tags>`<br/>  - **Egress**: `hop=<h> listener=<l> policy=<p> escaper=<e>(<kind>) dst=<host:port> conn=<tunnel\|reused\|new\|none> ssrf=<checked\|bypass>` | 排查命中了哪条路由/策略、哪个 GSLB 子集群、连接池是否复用（`reused` vs `new`）、重试次数与 `buffered`/`streaming` 模式 |
| **`3`**<br/>*(指纹与规则树)* | `X-Ferry-Trace: 3`<br/>签名：`lvl=3;ts=<ts>;sig=<hex>` | 包含 **Level `2` 全部**，并新增 2 个深度透视头：<br/>• **`x-ferry-diag-client`**：客户端真实身份与被动指纹摘要 `ip=<real_ip>(<src>) geo=<cc>/<reg> user=<u> fp=<family>(<dev>) ja4=<ja4> ja4h=<ja4h> anom=<anom>`<br/>• **`x-ferry-diag-match`**：逐条路由/策略跳过原因链（如 `canary:skipped(condition_false) -> ping:matched`；Egress 额外附带 `\| dns=[...]` 解析 IP 列表） | 排查真实 IP / XFF 还原错误、Geo 识别偏差、`JA4`/`JA4H` 伪装异常、为什么没命中预期高优路由、DNS 解析结果核对 |
| **`4`**<br/>*(底层网络/DNS/TLS)* | `X-Ferry-Trace: 4`（或 `>= 4`）<br/>签名：`lvl=4;ts=<ts>;sig=<hex>` | 包含 **Level `3` 全部**，并新增 **`x-ferry-diag-net`**：<br/>  - **Egress**: `dns=<resolver>(<strategy>),<HIT\|MISS> egress=<bind> tls=<mode> dialed=<addr>`<br/>  - **Ingress**: `scheme=<s> listener=<l> upstream=<u> sub=<s> dialed=<addr>` | 自定义 DNS 缓存是否命中、出口网卡绑定、MITM 模式与实际拨号地址 |

### 5.2 安全触发、防篡改等级签名与零信任跨跳传播

外部攻击者绝不允许随意加个头就探测内部路由树或篡改诊断等级。仅满足以下条件之一才激活对应等级：

1. **HMAC-SHA256 防篡改等级签名令牌（推荐跨公网排障）**：
   - Level `1`（向后兼容）：`X-Ferry-Trace: ts=1765204500;sig=<HMAC(secret, "1765204500")>`
   - Level `2` / `3` / `4`（等级纳入 HMAC 原文，杜绝把 `lvl=1` 篡改为 `lvl=3`）：
     ```http
     X-Ferry-Trace: lvl=2;ts=1765204500;sig=<hex(HMAC-SHA256(trace_secret, "lvl=2;ts=1765204500"))>
     ```
   - 校验时间戳漂移在 `±300s` 内，防止抓包重放；可通过 `ferry-ctl trace-token --level <1|2|3|4>` 一键签发。
2. **受信任内网 CIDR 免签快捷头**：
   - 当客户端 IP 命中 `trusted_cidrs`（落地配置为 `[trace] trusted_cidrs`，默认环回 + RFC 1918 私网，不含 IPv6 ULA）时，直接传 `X-Ferry-Trace: 1` ~ `4` 即可激活对应等级。
3. **跨跳透传与未授权剥离保护**：
   - **已验证请求（`level >= 1`）**：在多层 Ingress 回源与多级 Egress `ProxyChain` `CONNECT` 握手中自动向下一跳透传相同的 `X-Ferry-Trace` 等级（或原始签名令牌），使整条链路协同返回同等级诊断信息。
   - **未验证请求（`level == 0`）**：边缘首跳在转发前**强制剥离**外部伪造的 `X-Ferry-Trace` 请求头，彻底阻断公网攻击者借内网后跳 `trusted_cidrs` 越权套取拓扑的可能。

### 5.3 激活后的增强采集行为（`level >= 1`）

任意 `level >= 1` 激活后，数据面自动执行：
- 强制走 `match_route_with_trace` / `match_policy_with_trace`，在服务端 `FlightRecorder` 黑匣子中完整保留**每一条被跳过规则的精确原因**（无论响应头是 Level `1` 精简输出还是 Level `3` 全量直出，黑匣子均保留完整现场）；
- 按当前 `level`（`1` / `2` / `3`）渐进注入诊断响应头；
- **无条件**（即使返回 `200 OK` 且耗时仅 `0.05ms`）冻结写入 `FlightRecorder` 黑匣子，并脱敏记录请求/响应头快照。

---

## 6. 安全可控的在线“按条件抓包”（Live Tap / Wiretap）

面对“无法复现、只有特定外部客户/第三方回调才会触发”的幽灵故障，提供基于现有 **Condition DSL** 的受控实时窃听能力：

### 6.1 典型使用场景
- 只抓取某个客户 IP 访问支付接口的现场：`client_ip == "203.0.113.55" && req.path == "/v1/pay"`
- 只抓取内网某账号出网访问 OpenAI 失败的现场：`traffic.direction == "egress" && auth.user == "svc-ai" && dst.host == "api.openai.com"`
- 只抓取特定国家/染色标签流量：`geo.country == "DE" && has_tag("canary:v2")`

### 6.2 四重生产安全熔断护栏（架构不变量）

1. **强制自动过期（TTL）**：每次创建 Live Tap 必须指定生存时间，默认 `60s`，硬上限 `300s`，超时后台协程自动销毁规则。
2. **强制捕获上限（Max Events）**：默认最多捕获 `50` 条，硬上限 `500` 条，达上限立即自动关闭会话。
3. **并发会话配额**：全局最多同时存在 `3` 个活跃 Tap 会话，避免热路径多次求值影响 QPS。
4. **强制脱敏与有界截断**：强制经过 `redact_headers` 脱敏（`Authorization`、`Proxy-Authorization`、`Cookie`、`Set-Cookie`、`X-Api-Key`）；可选 Body 预览严格截断至 `4KB` 且默认关闭。

---

## 7. Admin API、Dashboard 与 `ferry-ctl` 工具链设计

### 7.1 Admin API 契约

| 方法 | 路径 | 用途 |
| :--- | :--- | :--- |
| `GET` | `/api/traces?direction=&status_min=&min_ms=&reason=&limit=50` | 查询黑匣子轨迹摘要列表（支持多维过滤） |
| `GET` | `/api/traces/{request_id}` | 获取单条请求的完整黑匣子 JSON（瀑布流 + 路由跳过树 + DNS/重试 + 脱敏头） |
| `DELETE` | `/api/traces` | 清空内存黑匣子缓存 |
| `POST` | `/api/tap/sessions` | 创建临时 Live Tap 条件抓包会话（返回 `session_id`） |
| `GET` | `/api/tap/sessions/{id}/stream` | SSE 实时流式接收命中 Tap 的脱敏轨迹 |
| `DELETE` | `/api/tap/sessions/{id}` | 手动提前终止 Tap 会话 |
| `GET` | `/api/doctor` | 执行节点自检（Upstream 探活、GSLB/BLACKHOLE、父代理连通性、证书到期、态势） |

### 7.2 Dashboard 内嵌“黑匣子追踪视图”

在现有 Ingress / Egress 双页面 Dashboard 中新增 **Trace Inspector（黑匣子抽屉/标签页）**：
- 顶部支持直接粘贴 `X-Request-Id` 秒查，或按 **方向（Ingress/Egress）、死因码、状态码、慢请求（>500ms）** 筛选；
- 点开任意一条轨迹，一屏展示四大模块：
  1. **横向甘特瀑布图（Stage Waterfall）**：各阶段起止时间条 + 占比高亮（一眼看出慢在 DNS、WAF、ICAP 还是上游 TTFB）；
  2. **规则决策树（Match Trace）**：绿色标注命中路由/策略，灰色标注每条跳过规则及原因（如 `country_mismatch`、`condition_false`、`port_not_allowed`）；
  3. **网络与选路明细**：Ingress 展示每次重试的目标/错误；Egress 展示 DNS 解析出的全部 IP、Anti-SSRF 拦截点与 Escaper 拨号路径；
  4. **脱敏头对比（Header Snapshot）**：高亮经过 `headers`/`tag` 插件增删改的字段。

### 7.3 `ferry-ctl` 排障四板斧

#### ① `ferry-ctl trace <request_id>` — 终端一键看瀑布图
```text
$ ferry-ctl trace req-01J9X8K9P1 --admin http://127.0.0.1:9090

REQUEST TRACE: req-01J9X8K9P1  [EGRESS | 403 Forbidden | 14.2ms]
Client: 10.0.1.15 (geo=CN, user=alice) -> Target: metadata.internal.corp:80
Reason: EGR_SSRF_PRIVATE_IP (anti-SSRF blocked resolved private/metadata IP 169.254.169.254)

STAGE WATERFALL
  parse_target      0.02ms  |█|
  proxy_auth        0.11ms  |█|                                   user=alice groups=[engineering]
  policy_match      0.08ms  |█|                                   matched=public_apis -> escaper=direct_internet
  plugin:rate_guard 0.05ms  |█|                                   allow (remaining=99)
  dns_resolve      13.80ms  |█████████████████████████████|       ips=[169.254.169.254]
  anti_ssrf         0.01ms  |█|                                   BLOCKED ip=169.254.169.254
```

#### ② `ferry-ctl probe` — 带 X 光签名发起实测并同屏出报告
```bash
# 探测 Ingress 链路（自动计算 HMAC X-Ferry-Trace，直接拉回服务端黑匣子）
ferry-ctl probe --ingress http://127.0.0.1:8080/v1/orders \
  --host api.example.com --admin http://127.0.0.1:9090 --trace-secret env://FERRY_TRACE_SECRET

# 探测 Egress 链路（测试 HTTP/HTTPS CONNECT + DNS + Anti-SSRF）
ferry-ctl probe --egress http://127.0.0.1:3128 --target https://ifconfig.io:443 \
  --admin http://127.0.0.1:9090
```

#### ③ `ferry-ctl tap` — 终端实时条件抓包
```bash
ferry-ctl tap --admin http://127.0.0.1:9090 \
  --filter 'traffic.direction == "egress" && dst.host == "ifconfig.io"' \
  --ttl 60 --max 20
```

#### ④ `ferry-ctl doctor` — 节点一键体检
```text
$ ferry-ctl doctor --admin http://127.0.0.1:9090

[PASS] Admin /ping healthy (uptime=3420s, posture=normal)
[PASS] Ingress upstream 'api_pool': idc_bj (2/2 healthy), idc_sh (1/1 healthy), BLACKHOLE=0%
[WARN] TLS cert 'shop.example.com' expires in 11 days
[PASS] Egress escaper 'direct_internet': DNS resolver ok (8ms)
[PASS] ferry-audit hash chain intact (head=9a4f...e12c, ingress_audited=1820, egress_departures=412)
```

---

## 8. 声明式配置 Schema（`[observability]`）

可在 `ferry.toml` 中按需配置，开箱即用零外部依赖：

```toml
[observability.flight_recorder]
enabled = true
max_entries = 500                 # 内存环形缓冲保留条数上限
max_memory_mb = 32                # 估算内存硬上限
slow_threshold_ms = 500           # 超过此耗时自动落入黑匣子
record_4xx = true                 # 4xx 自动记录
record_5xx = true                 # 5xx 自动记录
record_blocked = true             # WAF/ACL/Honeypot/SSRF/ICAP 拦截自动记录

[observability.headers]
proxy_status = "safe"             # off | safe (默认，不泄拓扑) | verbose (仅内网推荐)
server_timing = "on_trace"        # off | on_trace (默认) | always
traceparent = true                # 启用 W3C traceparent 继承与透传

[observability.trace]
hmac_secret = "env://FERRY_TRACE_SECRET"
max_clock_skew_secs = 300
trusted_cidrs = ["127.0.0.1/32", "10.0.0.0/8"]

[observability.live_tap]
enabled = true
max_concurrent_sessions = 3
max_ttl_secs = 300
max_events_per_session = 500
capture_body_bytes = 0            # 默认 0（不抓 body），排查时最大允许设为 4096

[observability.multi_hop]
node_id = "ferry-edge-sg-01"      # 写入 Proxy-Status / Server-Timing / X-Ferry-Via 的节点标识
max_hops = 8                      # 防环路最大跳数上限，超过立即返回 508 Loop Detected
propagate_trace_headers = true    # 向下一跳 Ingress/Egress CONNECT 透传 traceparent / X-Request-Id / X-Ferry-Trace
edge_sanitize = true              # 仅最外层出口向公网返回响应时按 proxy_status="safe" 裁剪内部跳点细节
```

---

## 9. 典型线上故障 3 分钟定位 Playbook

| 故障现象 | 传统排查痛点 | 使用 Ferry 黑匣子后的定位路径 |
| :--- | :--- | :--- |
| **Ingress 偶发 `502` 且平均耗时突增** | 翻 Nginx error.log 与多台后端日志拼时间戳 | Dashboard 筛选 `status>=500` → 展开黑匣子瀑布图，直接看到 `attempt#1` 对 `10.0.1.3:8080` `upstream_connect` 超时 3000ms，`attempt#2` 触发 Retry Budget 拒绝（`ING_UPSTREAM_TIMEOUT`） |
| **跨国用户（德国）未命中 EU GDPR 路由** | 逐行核对配置正则与 CDN 转发规则 | 用 `ferry-ctl probe` 或查看 `RequestTrace`：`ip_source=Direct`、`geo.country=null`，`match_trace` 明确提示 `region_mismatch (need ["EU"], got None)` → 秒定位漏配 CDN 回源段到 `trusted_proxies` |
| **Egress `curl -x` 报 `403` / `502`** | `CONNECT` 隧道不打印原因，反复试域名与端口 | `curl -v` 直接读到 `Proxy-Status: ferry; error=destination_ip_prohibited; details="EGR_SSRF_PRIVATE_IP"`，再跑 `ferry-ctl trace <id>` 看到 `dns_resolve` 返回了内网解析 IP |
| **AI/SSE 接口客户端等 10 秒才一次性吐出** | 怀疑模型慢或前端 EventSource 缓存 | 查看该请求的 `RequestTrace.domain_detail.buffering == "buffered"`，且 `upstream_ttfb=120ms` 但 `response_transfer=9800ms` → 10 秒定位路由未开启 `buffering = "streaming"` |

---

## 10. 多层 Ingress 与多层 Egress 级联追踪架构（Multi-Hop Tracing）

真实生产环境中，流量往往不是单跳直达，而是穿过 **多层 Ingress**（如 `CDN/Edge → 区域核心网关 → K8s 集群网关 → 应用`）或 **多层 Egress**（如 `办公/业务容器 → 内网出口代理 E1 --[ProxyChain]--> DMZ/出海出口代理 E2 → 外部站点`）。本节明确多跳拓扑下的追踪协议、防环路机制与 TLS 加密隧道物理边界。

### 10.1 多跳级联透传全景

```mermaid
sequenceDiagram
    participant C as Client
    participant L1 as Ferry Hop 1 (edge-sg / corp-bj)
    participant L2 as Ferry Hop 2 (core-bj / dmz-hk)
    participant DST as Upstream / Target

    C->>L1: Request / CONNECT target:443<br/>(可选 X-Ferry-Trace)
    Note over L1: 生成或继承 trace_id + X-Request-Id<br/>生成 span_1, hop=1, via=hop1
    L1->>L2: 透传 traceparent(span_1), X-Request-Id<br/>X-Ferry-Hop: 1, X-Ferry-Via: hop1<br/>X-Ferry-Trace (跨跳染色)
    Note over L2: 环路检查 (hop<=max_hops && !via.has(hop2))<br/>parent=span_1, 生成 span_2, hop=2
    L2->>DST: 建连 / 转发 (DNS + Anti-SSRF / GSLB)
    DST-->>L2: Response / TCP Connected
    L2-->>L1: Response / CONNECT 200 (或 403/502)<br/>Proxy-Status: hop2; ...<br/>Server-Timing: hop2.dns;dur=6, hop2.dial;dur=12
    Note over L1: 保留 hop2 条目并追加 hop1 自身耗时与状态<br/>最外层按 safe/verbose 决定是否裁剪 details
    L1-->>C: Proxy-Status: hop2; ..., hop1; ...<br/>Server-Timing: hop2.*, hop1.*
```

### 10.2 多层 Ingress 级联：四条“只追加、不覆盖”不变量

1. **主关联 ID 只继承不覆盖，逐跳派生子 Span**：
   - 首跳（L1）若未收到 `X-Request-Id` / `traceparent` 则生成全局唯一 ID；后续 L2、L3 **严禁覆盖** `trace_id` 与 `X-Request-Id`，只将上游传来的 `span_id` 记为 `parent_span_id` 并生成本跳 `span_id`。
2. **RFC 9209 `Proxy-Status` 按序追加定责**：
   - RFC 9209 规范原生定义 `Proxy-Status` 为有序列表（**离源站最近的跳在前，离客户端最近的跳在后**）。每一跳用自身 `node_id` 追加条目而非覆盖：
     ```http
     Proxy-Status: ferry-core-bj; error=connection_timeout; details="ING_UPSTREAM_TIMEOUT",
                   ferry-edge-sg; received-status=504
     ```
   - 运维无需登录节点即可一眼定责：`ferry-edge-sg` 健康，真正超时发生在 `ferry-core-bj` 回源阶段。
3. **W3C `Server-Timing` 带节点前缀逐跳叠加**：
   ```http
   Server-Timing: core-bj.route;dur=0.1, core-bj.ttfb;dur=42.0,
                  edge-sg.waf;dur=0.3, edge-sg.ttfb;dur=48.5
   ```
   - 通过 `edge-sg.ttfb (48.5ms) - core-bj.ttfb (42.0ms) = 6.5ms` 直接算出跨层专线网络 RTT，彻底消除“到底慢在网关还是慢在跨地域链路”的争执。
4. **跨跳防环路检测（Loop Protection）**：
   - 每跳在请求头递增 `X-Ferry-Hop` 并将自身 `node_id` 追加到 `X-Ferry-Via`（逗号分隔）；若检测到 `X-Ferry-Via` 已包含自身 `node_id` 或 `hop > max_hops`，立即终止转发并返回 `508 Loop Detected` + `ING_PROXY_LOOP`。

### 10.3 多层 Egress（`ProxyChain` 多跳代理）追踪机制与物理边界

多层 Egress 必须严格区分 **控制面（`CONNECT` 握手 / Plain HTTP）** 与 **数据面（TLS 密文隧道）** 两个阶段：

#### 1. `CONNECT` 建连阶段与 Plain HTTP —— 100% 逐跳全量 Trace
每一跳 `ProxyChain` 发往父级代理的 `CONNECT host:port HTTP/1.1` 本身都是明文 HTTP 交互：
- **向上游父代理注入头**：`EgressEscaper::ProxyChain` 在构造 `CONNECT` 请求时，自动携带 `traceparent`、`X-Request-Id`、`X-Ferry-Hop`、`X-Ferry-Via` 及已鉴权的 `X-Ferry-Trace`；
- **读取父代理 `CONNECT` 响应头（无论 `200` 还是 `4xx/5xx`）**：
  - **父代理失败（如 E2 触发 Anti-SSRF 返回 `403` 或 DNS 失败返回 `502`）**：E1 完整透传 E2 的 `Proxy-Status` 并追加 E1 自身状态返回给客户端：
    ```http
    Proxy-Status: ferry-dmz-hk; error=destination_ip_prohibited; details="EGR_SSRF_PRIVATE_IP",
                  ferry-corp-bj; received-status=403
    ```
  - **父代理成功（`200 Connection Established`）**：E1 在升级进入双向字节拷贝之前，先解析 E2 在 `200` 响应中附带的 `Server-Timing` 与 `Proxy-Status`（包含 E2 的 `dns`、`anti_ssrf`、`dial` 耗时与节点 ID），将其作为子跳明细写入 E1 自己的黑匣子，并视策略透传回客户端。

#### 2. `CONNECT 200` 之后的端到端 TLS 密文隧道 —— 客观边界与断开定责
- **物理边界（明确说明）**：`CONNECT 200` 之后客户端与目标站点建立端到端 TLS 加密隧道，不解密密文（非企业 TLS MITM 场景）时，中间任何一层 Egress 都无法向密文内的单条 L7 HTTP 请求插入头。
- **隧道级跨跳关联追踪**：因为 E1、E2、E3 在 `CONNECT` 握手阶段已共享同一个 `trace_id` 和 `X-Request-Id`，当隧道关闭或异常中断时，每一跳均会在各自 `FlightRecorder` 下以同一 `trace_id` 记录：
  - `tunnel_duration_ms`、`bytes_in`、`bytes_out`
  - 结构化断开原因 `close_reason`：`client_eof` | `upstream_eof` | `idle_timeout` | `tcp_reset` | `io_error`
- **实战定责效果**：当出现“长连接/大模型流式输出 30 秒必断”时，按 `trace_id` 并排对比 E1 与 E2 的黑匣子——若 E1 显示 `upstream_eof (30.01s)` 而 E2 显示 `idle_timeout (30.00s)`，10 秒即可定位是 E2 的 `idle_timeout_secs` 配小了。

### 10.4 跨层黑匣子聚合查询（零外部依赖 & OTel 双模）

1. **轻量/单机/小集群聚合（无需部署 Jaeger）**：
   - `ferry-ctl trace` 支持传入多个节点 Admin 地址（或由入口节点根据配置自动扇出查询）：
     ```bash
     ferry-ctl trace <trace_id_or_request_id> \
       --admins http://edge-sg:9090,http://core-bj:9090,http://dmz-hk:9090
     ```
   - CLI 并行拉取同一 `trace_id` 下的全部 `RequestTrace`，按 `parent_span_id` + `X-Ferry-Hop` 自动排序并渲染为 **跨层嵌套瀑布树**：
     ```text
     TRACE 4bf92f3577b34da6a3ce929d0e0e4736  [MULTI-HOP EGRESS | 403 Forbidden | 21.4ms]
     ├─ [hop=1] ferry-corp-bj (Egress -> proxy_chain: dmz-hk:3128)        21.4ms  status=403
     │   ├─ proxy_auth                                                     0.1ms  user=alice
     │   ├─ policy_match                                                   0.1ms  corp_overseas
     │   └─ escaper_dial (CONNECT dmz-hk:3128)                            21.1ms  parent_status=403
     │       └─ [hop=2] ferry-dmz-hk (Egress -> direct_internet)          14.2ms  status=403
     │           ├─ policy_match                                           0.1ms  dmz_allow_all
     │           ├─ dns_resolve                                           13.8ms  ips=[169.254.169.254]
     │           └─ anti_ssrf                                              0.0ms  EGR_SSRF_PRIVATE_IP
     ```
2. **大规模集群聚合（OpenTelemetry 标准）**：
   - 各层节点异步通过 OTLP/HTTP 将 `RequestTrace` 导出为标准 OpenTelemetry Span（共享 `trace_id`、严格串联 `parent_span_id`），在 Jaeger / Grafana Tempo / Datadog 中天然合并为一张完整的跨层 Ingress + Egress + 微服务调用火焰图。

---

## 11. 分期演进路线

| 阶段 | 交付范围 | 收益 |
| :--- | :--- | :--- |
| **Phase 1（核心黑匣子与标准头）** | `RequestTrace` + `FlightRecorder` 有界内存黑匣子；Ingress/Egress 全阶段计时与标准化错误码；RFC 9209 `Proxy-Status` + W3C `Server-Timing`（支持逐跳追加）；`GET /api/traces` & `/api/traces/{id}`；Dashboard 黑匣子瀑布抽屉；`ferry-ctl trace` | **解决 80% 线上单跳与多跳排障痛点**，零新增外部组件 |
| **Phase 2（多跳透传、按需透视与安全抓包）** | 多层 Ingress / Egress `ProxyChain` 的 `traceparent` + `X-Ferry-Hop/Via` 防环路与 `CONNECT` 响应头回带；HMAC `X-Ferry-Trace` X 光透视；Condition DSL Live Tap（SSE 流 + 安全护栏）；`ferry-ctl trace --admins` 多节点聚合树 / `probe` / `tap` / `doctor` | 打通多层网关级联定责、线上偶发幽灵问题与主动巡检 |
| **Phase 3（企业级全链路联动）** | 异步 OTLP 导出（Jaeger / Tempo / Datadog）；集群模式下由 `ferry-control` 按 `trace_id` / `X-Request-Id` 跨全网边缘节点统一检索黑匣子 | 融入企业统一 APM 与大规模集群运维体系 |
