# 03. 数据面核心设计

数据面是 Ferry 的心脏。它融合了 **Pingap 的有序插件管线与热更新机制**、**VEY 的 Escaper 出口抽象**、**Gately 的单端口协议复用** 以及 **GoEdge 的多级 CDN 缓存引擎**。

---

## 1. Ingress 监听与单端口协议复用

### 1.1 多协议监听矩阵
- **L7 协议**：HTTP/1.1、HTTP/2（h2 / h2c）、HTTP/3（QUIC）、WebSocket、gRPC / gRPC-Web。
- **L4 协议**：TCP 流式转发、UDP 会话转发（带会话表超时回收）、TPROXY 透明代理、SNI Proxy（不解密透传）。

### 1.2 单端口协议嗅探（借鉴 Gately）
在公网端口受限或追求极简入口（如仅暴露 `443/tcp` + `443/udp`）时，Listener 支持 **Peek-First 协议分流器（ProtocolMux）**：

```text
Incoming TCP Conn on :443
   │
   ├─► Peek First N Bytes (带严格 ReadHeaderTimeout 防慢速连接攻击)
   │     ├── 0x16 0x03 (TLS ClientHello) ──► 提取 SNI + ALPN
   │     │     ├── ALPN = h2 / http/1.1 ──► 终止 TLS 进入 L7 HTTP 引擎 (或按 SNI 透传)
   │     │     └── 特定 SNI 规则         ──► L4 SNI Proxy 透传至后端
   │     ├── "SSH-2.0-"                  ──► L4 TCP 转发至 SSH Escaper
   │     ├── HTTP Verb (GET/POST/...)    ──► 明文 HTTP / 301 跳转 HTTPS
   │     └── Fallback / Custom Matcher   ──► 默认 L4 后端或直接断开
```

### 1.3 真实客户端 IP 还原链
在连接建立最前端完成真实 IP 还原，写入不可篡改的 `ClientInfo`：
1. **L4 层**：支持 Linux **TOA**（通过 `getsockopt` 读取内核模块还原的源地址，借鉴 `TeaOSLab/toa`）及 **PROXY Protocol v1/v2**（仅对可信 CIDR 开启）。
2. **L7 层**：按可信代理列表（`trusted_proxies`）自右向左解析 `X-Forwarded-For` / `Forwarded` / 自定义头（如 `CF-Connecting-IP`）。

---

## 2. 全周期钩子与有序可组合 Plugin 管线（融合 Pingap + Nginx 11 阶段 + BFE 9 回调）

彻底告别巨石式请求处理函数。在对比 **Nginx 11 阶段** 与 **BFE 9 回调点** 后，Ferry 将单次连接与 HTTP 请求拆解为 **11 个覆盖连接、请求、流式体、错误降级与日志的完整生命周期钩子**：

```mermaid
flowchart LR
    C1["0a. on_accept\n(L4并发限制/IP黑名单)"]
    C2["0b. on_tls_handshake\n(SNI拒握/mTLS/Ticket)"]
    P1["1. on_tenant_resolve\n(Host/VIP->租户/可信IP)"]
    P2["2. on_request_filter\n(WAF/认证/频控/重写/染色)"]
    P3["3. on_request_body_chunk\n(流式请求体审查/限大)"]
    P4["4. on_cache_lookup\n(缓存键/命中/Singleflight)"]
    P5["5. on_upstream_peer\n(GSLB/SubCluster/Escaper)"]
    P6["6. on_upstream_request\n(回源Header/签名/Mirror)"]
    P7["7. on_response_filter\n(响应头/缓冲切换/缓存写)"]
    P8["8. on_response_body_chunk\n(流式压缩/脱敏/带宽限速)"]
    P9["9. on_error / on_logging\n(错误降级/日志/实时指标)"]

    C1 --> C2 --> P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7 --> P8 --> P9
```

### Plugin Trait 抽象示意

```rust
#[async_trait]
pub trait HttpPlugin: Send + Sync {
    fn name(&self) -> &str;
    fn category(&self) -> &str;

    /// 请求头过滤阶段：返回 Continue 继续，ShortCircuit(Response) 直接短路返回（WAF/认证/重定向/降级）
    async fn on_request_filter(&self, ctx: &mut RequestContext) -> PluginResult {
        Ok(PluginAction::Continue)
    }

    /// 流式请求体分片钩子（有界内存，支持大文件流式转发与前置窗口 WAF 检查）
    async fn on_request_body_chunk(&self, _ctx: &mut RequestContext, _chunk: &mut Bytes, _eos: bool) -> PluginResult {
        Ok(PluginAction::Continue)
    }

    async fn on_upstream_request(&self, ctx: &mut RequestContext) -> PluginResult {
        Ok(PluginAction::Continue)
    }

    async fn on_response_filter(&self, ctx: &mut RequestContext) -> PluginResult {
        Ok(PluginAction::Continue)
    }

    /// 流式响应体分片钩子（支持 SSE 零延迟直通、流式压缩、带宽整形与响应审计）
    async fn on_response_body_chunk(&self, _ctx: &mut RequestContext, _chunk: &mut Bytes, _eos: bool) -> PluginResult {
        Ok(PluginAction::Continue)
    }

    /// 错误拦截与降级（对标 Nginx error_page / BFE 降级）
    async fn on_error(&self, _ctx: &mut RequestContext, _err: &ProxyError) -> Option<Response> {
        None
    }

    async fn on_logging(&self, ctx: &RequestContext) {}
}
```

### 编排规则
- 每个 `Route`（或 `Tenant` / `Listener` 全局）通过有序数组声明插件链，且任意插件均支持绑定 **Condition DSL 触发条件**（详见 [07. 路由、条件引擎与高级流量治理设计](07-traffic-governance-and-routing.md)），例如：`plugins = ["ip_acl", "waf_crs", "rate_limit", "oidc_auth", "cache", "zstd_compress"]`。
- 支持 **短路响应（Short-Circuit）**：WAF 拦截、认证跳转、缓存命中、黑洞降级或静态文件响应均直接结束上游流程，但仍保证进入 `on_response_filter`（可选）与 `on_logging` 钩子，确保审计与指标不遗漏。
- 支持 **Buffered vs Streaming 缓冲切换**：常规 Web/API 默认开启有界缓冲隔离慢客户端，SSE / AI LLM / gRPC Streaming 路由关闭缓冲实现逐块实时 `flush`（详见 [08. 性能工程、背压流控与核心协议规范](08-performance-reliability-and-protocols.md)）。
- 预留 **三层自定义扩展机制（`ForwardAuth` 外接鉴权 + 可选受控 Wasm 沙箱）**：遵循“不照搬重型 Serverless V8/JIT、优先轻量 `ForwardAuth`、按需 `--features wasm` 开启零 JIT 纯计算沙箱与 `Fuel` 双熔断”原则，完整取舍与红线规范详见 [20. 扩展性架构取舍与演进规范](20-extensibility-forward-auth-and-wasm-design.md)。

---

## 3. Escaper 出口路由抽象（借鉴 VEY）

传统反向代理通常把“回源”写死为单一的 HTTP Upstream。Ferry 引入 VEY 的 **`Escaper`** 概念，把所有出站目标统一抽象为可嵌套、可编排的出口模块：

| Escaper 类型 | 职责与典型场景 |
| :--- | :--- |
| **`upstream_pool`** | 标准反向代理后端池（升级为 **两级 Cluster → SubCluster → Instance**）：支持跨机房 GSLB 权重与就近溢出、**`BLACKHOLE` 过载保护**、慢启动、异常驱逐、动态 DNS 定期刷新、幂等安全重试（带 Retry Budget）与精细连接池复用（详见 [07](07-traffic-governance-and-routing.md) 与 [08](08-performance-reliability-and-protocols.md)）。 |
| **`direct_egress`** | 正向/透明代理直连出口：支持指定出口网卡、多出口 IP 轮询/绑定、Happy Eyeballs IPv4/IPv6 优先策略与自定义 DNS 解析器。 |
| **`proxy_chain`** | 代理级联出口：通过上级 HTTP CONNECT / SOCKS5 / QUIC / TLS 隧道转发流量，支持多跳链式路由。 |
| **`route_escaper`** | 动态路由选择器：基于目标域名后缀、CIDR、GeoIP、请求头或认证用户标签，将流量分发至不同的子 Escaper。 |
| **`static_fs`** | 本地静态文件系统：支持零拷贝 `sendfile`、目录索引、SPA Fallback、ETag / Range。 |
| **`object_storage`** | 对象存储原生回源（借鉴 GoEdge）：支持 S3 / 阿里云 OSS / 腾讯云 COS 私有桶鉴权回源。 |

这种设计的最大收益：**反向代理（CDN/网关）与正向/透明代理（企业出口网关）共享 90% 的连接管理、ACL、审计与可观测性代码**。

---

## 4. 多级 CDN 缓存引擎（借鉴 GoEdge + Pingora Cache）

针对 CDN 加速场景，Ferry 设计分层的可插拔缓存存储：

1. **L1 内存热缓存（Memory Cache）**：
   - 使用分片 TinyLFU / S3-FIFO 淘汰策略，存放热点小对象（如 `< 256KB` 的静态资源与热点 API 响应），零磁盘 I/O。
2. **L2 磁盘缓存（Disk Storage）**：
   - **元数据索引与内容体分离**：借鉴 GoEdge 的 `EnableKVCacheStore` 演进方向，使用嵌入式 LSM-Tree（如 `fjall` / `rocksdb`）或环形日志索引管理缓存键、过期时间、ETag、Vary 与 Tag，避免 SQLite 高并发写锁瓶颈。
   - **大文件分片缓存（Partial / Range Caching）**：按固定分片（如 1MB/4MB）存储大文件与音视频流，支持客户端 Range 请求按片回源与并发拼接。
3. **高并发回源保护**：
   - **请求合并（Request Coalescing / Singleflight）**：同一缓存键未命中或过期时，仅放行 1 个回源请求，其余并发请求等待流式复用响应体，彻底防缓存击穿。
   - **Stale-While-Revalidate / Stale-If-Error**：缓存过期或源站 5xx 时，先返回陈旧缓存并异步刷新，保障可用性。
4. **精准清理与预热**：
   - 支持按精确 URL、目录前缀、正则、Cache-Tag 批量失效（集群模式下经 `ferry-control` 秒级广播至全网节点）。

---

## 5. 零停机热重载与平滑重启（借鉴 Pingap）

将配置变更严格划分为两类，避免“改一条路由就要重启进程”：

| 变更类型 | 涉及范围 | 生效机制 | 连接影响 |
| :--- | :--- | :--- | :--- |
| **热数据变更（Hot Reload）** | 路由规则、Upstream 节点、插件参数、WAF 规则、TLS 证书、Escaper 策略 | 后台构建并校验新快照 → `ArcSwap` 原子替换内存指针 | **0 中断**，毫秒级生效 |
| **冷拓扑变更（Graceful Upgrade）** | 新增/删除监听端口、二进制版本升级、底层网络参数变更 | **Socket Handover**（经 Unix Socket / SCM_RIGHTS 将监听 FD 移交新进程，旧进程进入优雅排空期） | **0 丢包**，长连接优雅排空 |

每次变更前自动执行与 `ferry-ctl test` 相同的预检流水线（语法校验 → 引用完整性校验 → 正则编译 → 证书解析），任何失败均原子回滚，绝不破坏当前运行态。
