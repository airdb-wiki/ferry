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

## 2. 有序可组合的 Plugin 管线（借鉴 Pingap）

彻底告别巨石式请求处理函数。Ferry 将一次 HTTP 请求拆解为 **7 个标准生命周期钩子**：

```mermaid
flowchart LR
    P1["1. on_early_request\n(IP黑白名单/连接限制)"]
    P2["2. on_request_filter\n(WAF/认证/限流/重写)"]
    P3["3. on_cache_lookup\n(缓存键生成/命中判断)"]
    P4["4. on_upstream_peer\n(路由/负载均衡/Escaper选择)"]
    P5["5. on_upstream_request\n(回源Header/签名/OSS适配)"]
    P6["6. on_response_filter\n(响应头/WAF出向/压缩/缓存写)"]
    P7["7. on_logging\n(访问日志/实时指标/事件上报)"]

    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7
```

### Plugin Trait 抽象示意

```rust
#[async_trait]
pub trait HttpPlugin: Send + Sync {
    fn name(&self) -> &str;
    fn category(&self) -> &str;

    /// 请求过滤阶段：返回 Continue 继续，ShortCircuit(Response) 直接短路返回（如 WAF 拦截/重定向/静态响应）
    async fn on_request_filter(&self, ctx: &mut RequestContext) -> PluginResult {
        Ok(PluginAction::Continue)
    }

    async fn on_upstream_request(&self, ctx: &mut RequestContext) -> PluginResult {
        Ok(PluginAction::Continue)
    }

    async fn on_response_filter(&self, ctx: &mut RequestContext) -> PluginResult {
        Ok(PluginAction::Continue)
    }

    async fn on_logging(&self, ctx: &RequestContext) {}
}
```

### 编排规则
- 每个 `Location`（或 `Server` 全局）通过有序数组声明插件链，例如：`plugins = ["ip_acl", "waf_crs", "rate_limit", "oidc_auth", "cache", "zstd_compress"]`。
- 支持 **短路响应（Short-Circuit）**：WAF 拦截、认证跳转、缓存命中、静态文件响应均直接结束上游流程，但仍保证进入 `on_response_filter`（可选）与 `on_logging` 钩子，确保审计与指标不遗漏。
- 预留 **Wasm / 脚本扩展插件**：后续以沙箱化 Wasm（替代重量级 V8）承载用户自定义边缘逻辑。

---

## 3. Escaper 出口路由抽象（借鉴 VEY）

传统反向代理通常把“回源”写死为单一的 HTTP Upstream。Ferry 引入 VEY 的 **`Escaper`** 概念，把所有出站目标统一抽象为可嵌套、可编排的出口模块：

| Escaper 类型 | 职责与典型场景 |
| :--- | :--- |
| **`upstream_pool`** | 标准反向代理后端池：支持主备分组、权重轮询、最小连接、一致性 Hash（按 IP/Header/URI）、主动/被动健康检查与连接池复用。 |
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
