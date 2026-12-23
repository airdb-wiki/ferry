# 06. 技术栈选型、目录规划与演进路线

---

## 1. 技术栈选型权衡

基于四个参考项目的实践经验，核心决策在于 **数据面** 与 **控制面** 的语言及框架组合：

### 方案对比

| 维度 | 方案 A：纯 Rust 全栈（推荐） | 方案 B：Rust 数据面 + Go 控制面（混合） | 方案 C：纯 Go 全栈 |
| :--- | :--- | :--- | :--- |
| **数据面底座** | Rust + Pingora / Tokio + Quinn + Rustls/BoringSSL | Rust + Pingora / Tokio | Go `net/http` + `quic-go` + Coraza |
| **控制面底座** | Rust (Axum + Tonic gRPC + SeaORM/SQLx) | Go (Tonic/gRPC + GORM + lego ACME) | Go 全家桶 |
| **性能与内存** | 极优（无 GC 尾延迟、低内存占用） | 数据面极优，控制面开发极快 | 良好，大内存缓存与超高并发下 GC 调优成本高 |
| **生态成熟度** | 核心代理极强；ACME/云 DNS SDK 需封装 | **综合最强**：数据面极致性能 + Go 丰富的云 SDK/ACME/Coraza 生态 | 生态最全，单语言心智负担最低 |
| **单机单二进制体验** | **最佳**（真正单二进制整合全部能力） | 稍弱（单机模式若要零依赖，控制能力仍需 Rust 内置） | 极佳（类似 Gately） |

### 推荐策略：Rust 核心单二进制（Core-First），控制面按需解耦

1. **数据面与单机运行时（`ferry`）**：坚定采用 **Rust**，以 **Cloudflare Pingora**（L7 HTTP/1/2/gRPC + Socket Handover）与 **Tokio + Quinn**（L4 TCP/UDP/ProtocolMux + HTTP/3 + Escaper）构建核心引擎。
2. **权限隔离防火墙（`ferry-fw`）**：采用 **Rust**（直接通过 Netlink crate 操作 `nftables`，单二进制体积极小、零运行时依赖、内存安全）。
3. **Web 管理界面（`ferry-ui`）**：TypeScript + React/Vue + Vite（构建产物通过 `rust-embed` 编译进单机二进制，集群模式也可独立部署）。
4. **集群控制面（`ferry-control`）**：接口以 **Protobuf / gRPC** 为唯一真相源；初期可与核心同仓用 Rust（Tonic + Axum）快速统一类型，未来如果接入大量多云 SDK（30+ DNS / 对象存储 / 支付计费），也可无痛用 Go 实现兼容同一 Protobuf 契约的扩展服务。

> 注：以上为默认推荐方案，在启动代码前可根据团队语言偏好调整为纯 Go 或混合方案。

---

## 2. 推荐 Workspace 目录规划（Rust Cargo Workspace）

参考 `vicanso/pingap` 与 `VEY-OSS/vey` 的清晰 Crate 分层，避免循环依赖：

```text
ferry/
├── Cargo.toml                      # Workspace 根配置
├── README.md
├── docs/                           # 架构与 RFC 设计文档
├── proto/                          # 控制面 / Keyless / 防火墙 Protobuf 契约（对标 EdgeCommon）
├── crates/
│   ├── ferry-core/                 # 共享基础类型、TrafficDirection (Ingress/Egress)、RequestContext、RingBuffer 实时指标
│   ├── ferry-expr/                 # 预编译 Condition DSL 表达式引擎与只读上下文变量表（req.*/dst.*/零 ReDoS）
│   ├── ferry-policy/               # 纯泛型高性能索引与策略引擎（DomainMatcher Trie / PathRouter Radix / CidrMatcher / MatchTrace）
│   ├── ferry-config/               # 统一声明式 [ingress.*]/[egress.*] Schema、校验器、ConfigStore、迁移导入
│   ├── ferry-ratelimit/            # 独立限流与带宽整形引擎（TokenBucket / GCRA / SlidingWindow / RAII ConnLimiter / BandwidthLimiter）
│   ├── ferry-transport/            # Listener、ProtocolMux 协议嗅探、TOA/ProxyProtocol、TLS/ACME/Ticket轮转/Keyless
│   ├── ferry-plugin/               # 全周期 HttpPlugin Trait 及内置插件（Auth/RateLimit/Headers/Rewrite/Tag/Audit/ICAP/ExtProc...）
│   ├── ferry-upstream/             # 入站回源域：两级 GSLB/SubCluster/BLACKHOLE、动态DNS、StaticFS、DirectResponse、S3/OSS
│   ├── ferry-ingress/              # 入站引擎域：IngressServer + Tenant/Route 路由 + 插件管线 + 缓冲/SSE 流式 + Mirror（依赖 ferry-upstream）
│   ├── ferry-escaper/              # 出站逃逸域：EgressEscaper（Direct bind_ip / ProxyChain 多跳级联 / Deny）+ 反 SSRF DNS 校验
│   ├── ferry-egress/               # 出站引擎域：EgressServer + HTTP CONNECT / 正向代理 + Proxy-Auth + 目标域名 ACL（依赖 ferry-escaper）
│   ├── ferry-waf/                  # 快路径 IP/GeoIP/频控、CRS 规则引擎、JS/Captcha 挑战与自动封禁联动（Phase 2）
│   ├── ferry-cache/                # L1 内存缓存 + L2 磁盘 KV/Range 分片缓存 + Singleflight 回源合并（Phase 3）
│   ├── ferry-proxy/                # 统一薄组装层：FerryEngine（双域 ArcSwap 热重载）+ 内嵌双页面 Dashboard (/ingress & /egress)
│   └── ferry-control-client/       # 集群模式 gRPC 同步客户端与 LKG 本地容灾缓存（Phase 4）
├── bin/
│   ├── ferry/                      # 主入口（单机模式 & 边缘节点模式统一二进制）
│   ├── ferry-fw/                   # 权限隔离防火墙守护进程（nftables / firewalld）
│   ├── ferry-control/              # 分布式集群控制面服务（Phase 4）
│   ├── ferry-keyless/              # Keyless TLS 私钥签名服务（Phase 4）
│   └── ferry-ctl/                  # 运维 CLI（test / reload / migrate / simulate / bench）
└── web/                            # Web 管理台前端源码（编译后可嵌入 ferry 或独立部署）
```

---

## 3. 分阶段演进路线图（Roadmap）

坚持 **“先做小而美的单机生产级内核，再横向长出安全/缓存肌肉，最后纵向生长为分布式集群”**，避免一开始就陷入 GoEdge 式的庞大控制面泥潭。

### Phase 1：MVP — 极速可控的现代反向代理（单机可用）
- **目标**：跑通 `ferry` 单二进制核心链路，具备替代 Nginx/Caddy 基础反代的能力，并同步建立对标 Nginx 的压测基线。
- **交付项**：
  - `ferry-config` & `ferry-expr`：TOML 配置解析、强校验、`ferry-ctl test` 预检、基础 `Tenant`（默认隐式 `default`）与基础 Condition DSL。
  - `ferry-transport`：HTTP/1.1 + HTTP/2 + 自动 ACME（HTTP-01 / DNS-01）+ `ssl_reject_handshake` + 真实 IP 还原（ProxyProtocol/XFF）+ 全链路超时矩阵。
  - `ferry-plugin`：全周期插件管线框架（含流式 Body 钩子与 `buffered/streaming` SSE 切换）+ 核心基础插件（Header 修改、Rewrite/Redirect、`limit_conn`/`limit_req`、IP 黑白名单、Gzip/Brotli/Zstd 压缩、Basic/JWT/Forward Auth）。
  - `ferry-escaper`：`upstream_pool`（SWRR/WLC/一致性 Hash + 主动/被动健康检查 + 动态 DNS 刷新 + 幂等安全重试）与 `static_fs`。
  - 运维与基线：`ArcSwap` 内存热重载 + Socket Handover 平滑重启（两阶段 `GOAWAY` 排空）+ Nginx 对标 Benchmark 脚本。

### Phase 2：All-in-One 边界体验、安全加固与灰度治理（对标 Gately + Pingap + Nginx/BFE 核心模块）
- **目标**：补齐开箱即用的单机网关体验、纵深防护与流量治理原语。
- **交付项**：
  - 单端口协议复用（443 端口分流 HTTPS / SNI Proxy / SSH / 自定义 TCP）。
  - 流量治理原语：流量染色（`tag`）、异步流量镜像（`mirror`）、自定义错误降级（`on_error`）、连接级下行带宽限速（`limit_rate` / `limit_rate_after`）。
  - `ferry-waf`：快路径规则 + OWASP CRS 规则集支持 + CC 防护 / JS Challenge。
  - `ferry-fw`：独立权限隔离防火墙进程（Unix Socket + `nftables` Named Set 带 TTL 自动过期）。
  - 内嵌 Web 管理 UI + 15 分钟零依赖实时指标看板 + 路由/Condition 匹配模拟器。
  - 内置认证门户（OIDC / TOTP / Passkey）与基础 DDNS。

### Phase 3：CDN 缓存引擎、两级 GSLB 与多协议出口编排（对标 GoEdge Node + VEY + BFE 调度）
- **目标**：具备高性能 CDN 边缘节点、多机房七层接入网关与企业级出口代理能力。
- **交付项**：
  - `ferry-cache`：L1 内存 + L2 磁盘分层缓存、LSM KV 元数据索引、Singleflight 回源合并、Slice/Range 大文件分片缓存、Stale-While-Revalidate。
  - 高级调度与容灾：两级 `Cluster → SubCluster → Instance` GSLB 权重调度、就近溢出、慢启动（Slow Start）、**`BLACKHOLE` 过载黑洞保护**与 Retry Budget。
  - 协议与出口增强：HTTP/3（QUIC）、Linux TOA 支持、TPROXY/SOCKS5、`direct_egress` / `proxy_chain` / `route_escaper` 多跳出口、S3/OSS 对象存储回源、本地 TLS Session Ticket 轮转。
  - 高性能异步日志管线（JSON / ClickHouse / Loki / S3 WORM 防篡改哈希链与 PII 脱敏）与 Prometheus/OTel 完整遥测。
  - 外置合规审查插件：支持 **gRPC `ExtProc` 双向流**（自研 DLP / AI LLM 护栏）与 **ICAP（RFC 3507 `REQMOD`/`RESPMOD` + Preview 204）**（对接 ClamAV / 商业 DLP），含租户级 `fail_open/fail_closed` 与异步旁路模式（详见 [09. 合规与审计架构设计](09-compliance-and-audit.md)）。

### Phase 4：分布式集群控制面与企业安全卸载（对标 GoEdge Cluster + BFE Cluster + VEY Keyless）
- **目标**：支持多租户、数百上千节点的集中管控与高安全合规部署。
- **交付项**：
  - `ferry-control`：基于 Protobuf/gRPC 双向流的增量配置下发（租户/路由/GSLB 权重/Ticket Key）、控制面三权分立（RBAC）与操作防篡改审计、节点心跳监控、全网缓存一键刷新/预热、全网恶意 IP 联动封禁。
  - 多云智能 DNS 调度（健康检查自动切换）与集中式 ACME 证书分发。
  - `ferry-keyless`：无私钥边缘 TLS 握手卸载服务（核心链路已在 `v0.2.0-alpha.2` 提前落地，HSM/KMS 后端待实现）。
  - 配置存储支持 etcd 与关系型数据库（PostgreSQL / MySQL），以及 Nginx / BFE / Caddy / GoEdge 配置迁移工具。

---

## 4. 架构决策归档与当前 Workspace 落地状态

上述初始化前的四项选型已在 `airdb/ferry`（`v0.1.0` / `v0.2.0-alpha.2`）中全部拍板落地：

1. **开发语言与运行时**：采用 **100% 纯安全 Rust**（基于 `Tokio` + `Hyper 1.x` + `Rustls` 构建单二进制无 GC 数据面与内嵌 `:9090` 管理台，静态编译适配 `airdb/rustbox` 极简容器）。
2. **双域与 Workspace 实际 Crate 演进（共 20 Crates + 5 Binaries）**：
   - 草案中的 `ferry-policy` 已定名为 **`crates/ferry-router`**；
   - 在初版规划之上新增了 **`crates/ferry-audit`**（WORM 哈希链、ICAP 与 Prompt DLP）、**`crates/ferry-trace`**（`FlightRecorder`、RFC 9209 `Proxy-Status`、W3C `Server-Timing` 与 Live Tap）、**`crates/ferry-mirror`**（异步流量镜像与 Shadow Diff）、**`crates/ferry-conn`**（单机 50K 长连接治理）、**`crates/ferry-fingerprint`**（零解密 `JA3`/`JA4`/`JA4H` 与反伪装）以及 **`crates/ferry-tls`**（纯 Rust `ring` 本地 PKI、双向 mTLS 与 HTTPS 回源）；
   - 五个可执行二进制为 `ferry`、`ferry-ctl`、`ferry-fw`、`ferry-fcgen`（MITM 证书签发，[RFC 21](21-fake-cert-generator-and-ca-isolation-design.md)）与 `ferry-keyless`（远端私钥签名，[RFC 22](22-keyless-ssl-and-ingress-key-isolation-design.md)）；后两者已在 `v0.2.0-alpha.2` 提前落地，`ferry-control` 分布式集群控制面仍保留在 Phase 4 路线图中。
3. **WAF 引擎**：在 `crates/ferry-waf` 中实现了纯 Rust 无锁 OWASP CRS 风格异常评分引擎、JS Challenge、战时态势（`SecurityPosture`）0ms 联动与 `ferry-fw` 自动封禁。
