# Ferry

> **Ferry**：下一代高性能、双模态（单机开箱即用 / 分布式集群可扩展）统一边缘网关、CDN 与安全代理平台。

## 从任务开始

| 你想做什么 | 推荐阅读顺序 |
| --- | --- |
| 第一次运行 Ferry | [本机启动](docs/guides/quickstart.md) → [接入上游](docs/guides/reverse-proxy.md) → [演练回滚](docs/guides/reload.md) |
| 设计流量路径 | [总体架构](docs/02-architecture.md) → [双域策略](docs/10-ingress-egress-and-policy-architecture.md) → [路由治理](docs/07-traffic-governance-and-routing.md) |
| 评审 AI Agent 的出站权限 | [出口边界](docs/guides/agent-egress.md) → [AI 网关设计](docs/14-ai-agent-gateway-dlp-and-failover.md) |
| 准备上线 | [缓存验收](docs/guides/cache.md) → [灰度与回退](docs/guides/rollout.md) |
| 处理线上故障 | [按症状分诊](docs/guides/triage.md) → [耗时分析](docs/runbook-trace-and-timing-analysis.md) |

编号 01–19 的文章保留原有设计编号，便于查阅历史讨论。设计目标、容量基线和路线图需要结合实际版本与部署环境验证。操作指南单独列出实验前提、预期结果和退出步骤。

## 设计来源

Ferry 融合了六大开源网络基础设施项目的核心设计哲学（两大工业基石 + 四大现代标杆）：

- **[Nginx](https://nginx.org/)**：严谨的 11 阶段 HTTP 状态机、背压与缓冲/流式切换（Web 与 AI SSE 兼顾）、连接与带宽精细限速（`limit_conn` / `limit_req` / `limit_rate`）、Slice 分片缓存、幂等重试、`mirror` 镜像与 `ssl_reject_handshake`。
- **[BFE (Baidu Front End)](https://github.com/bfenetworks/bfe)**：超大规模多租户隔离域（`Product/Tenant` + VIP/Host）、两级路由与预编译 `Condition` 表达式引擎、跨机房两级调度（`Cluster → SubCluster` GSLB）与 `BLACKHOLE` 过载黑洞保护、流量染色（Tagging）及多节点 TLS Session Ticket 轮转。
- **[GoEdge](https://github.com/TeaOSLab)**：分布式 CDN 集群调度、多级缓存引擎、权限隔离系统防火墙（`firewall-server`）与 L4 真实 IP 透传（TOA / Proxy Protocol）。
- **[VEY](https://github.com/VEY-OSS/vey)**：严谨的 `Listener → Policy/Audit → Escaper` 三段式抽象、多协议代理与链路编排、Keyless TLS 私钥卸载与极致异步性能。
- **[Pingap](https://github.com/vicanso/pingap)**：基于 Rust / Pingora 的内存安全数据面、有序可组合插件管线、声明式配置与多后端存储、零停机热重载 / Socket 平滑交接、内置轻量观测面板。
- **[Gately](https://github.com/wangwanjie/gately)**：单二进制 Local-First 体验、单端口多协议复用、标准化 WAF（OWASP CRS）+ 自动封禁、ACME / DDNS / 内置身份认证（Forward Auth / OIDC / Passkey）。

---

## 核心定位与设计原则

1. **双模态演进（Standalone → Cluster）**
   - **单机模式（Standalone）**：单二进制启动，内置轻量 Web UI、本地配置存储与 15 分钟实时指标看板，无需 MySQL / Redis / Prometheus，5 分钟内跑通生产级 HTTPS 反向代理 + WAF + 缓存。
   - **集群模式（Cluster）**：无缝接入控制面（`ferry-control`），支持数百上千边缘节点通过 gRPC 双向流进行配置增量下发、证书同步、DNS 调度与全网封禁联动。
2. **协议与方向统一（L4 + L7 / 正向 + 反向 + 透明）**
   - 统一抽象入口监听器（含单端口协议嗅探复用）与出口路由（`Escaper`），同一引擎既能做网站 CDN / API 网关，也能做企业级出口代理、多跳级联与四层转发。
3. **管线化而非巨石逻辑**
   - 所有请求处理（真实 IP 还原、认证、WAF、限流、缓存、重写、压缩、回源）均拆解为标准化的有序 `Plugin` 阶段，拒绝数千行耦合的请求处理函数。
4. **安全最小权限原则**
   - 数据面进程以非特权用户运行；系统防火墙（`nftables`/`firewalld`）通过独立的 `ferry-fw` 守护进程隔离开来；高敏 TLS 私钥支持通过 `ferry-keyless` 卸载。
5. **零停机运维**
   - 区分“热数据变更（路由/上游/插件/证书 → 内存原子热重载）”与“监听端口变更（Socket Handover 平滑交接）”，全流程支持配置预检（`--test`）。

---

## 设计文档目录

| 编号 | 文档 | 核心内容 |
| :--- | :--- | :--- |
| 01 | [参考项目深度拆解与取舍矩阵](docs/01-references-analysis.md) | 横向拆解 Nginx、BFE、GoEdge、VEY、Pingap、Gately 六大标杆的架构亮点与短板，明确 Ferry 融合取舍 |
| 02 | [总体架构设计](docs/02-architecture.md) | 单机/集群双模态拓扑、核心进程拆分、五层正交分层与架构不变量 |
| 03 | [数据面核心设计](docs/03-data-plane-design.md) | 协议复用监听器、全周期 11 钩子插件管线、Escaper 出口编排、多级缓存与零停机重载 |
| 04 | [安全与 WAF 架构设计](docs/04-security-and-waf.md) | 租户隔离防护、CRS 规则引擎、人机挑战、内置认证网关、TLS 防扫源/Ticket 轮转/Keyless 与 `ferry-fw` |
| 05 | [控制面、配置与可观测性设计](docs/05-control-plane-and-config.md) | 统一声明式 Schema、多存储后端、gRPC 增量同步、Nginx/BFE/GoEdge 配置映射与内嵌 UI/Metrics |
| 06 | [技术栈选型、目录结构与演进路线](docs/06-tech-stack-and-roadmap.md) | Rust/Go 选型权衡、Cargo Workspace 规划与 MVP → 集群化的四阶段路线图 |
| 07 | [路由、条件引擎与高级流量治理设计](docs/07-traffic-governance-and-routing.md) | BFE 风格多租户（Tenant/VIP）、Condition DSL 表达式、两级 GSLB/SubCluster 与 `BLACKHOLE` 保护、安全重试/染色/镜像 |
| 08 | [性能工程、背压流控与核心协议规范](docs/08-performance-reliability-and-protocols.md) | Nginx 风格缓冲/SSE 流式切换、全链路超时矩阵、`limit_rate` 带宽整形、动态 DNS、核心协议草案与 Benchmark SLA |
| 09 | [合规与审计架构设计](docs/09-compliance-and-audit.md) | 留痕/在线审查解耦、PII 脱敏与 WORM 防篡改哈希链、ICAP (RFC 3507) + gRPC ExtProc 双协议外审、控制面三权分立 |
| 10 | [Ingress / Egress 双域对称架构与 `ferry-policy` 设计](docs/10-ingress-egress-and-policy-architecture.md) | `ferry-ingress`/`ferry-upstream` 与 `ferry-egress`/`ferry-escaper` 双域拆分、`ferry-policy` 纯泛型索引引擎、`ferry-ratelimit` 与双页面 Dashboard |
| 11 | [品牌视觉与 AGW 图标设计规范](docs/11-brand-and-icon-design.md) | AGW（Agent Gateway · Agent Going Well）默认 `favicon.svg` 的设计寓意、配色 Token 与工程引用规范 |
| 12 | [红蓝对抗与攻防演练架构设计](docs/12-red-blue-exercise-design.md) | 四级战时态势一键切换（`SecurityPosture`）、欺骗蜜罐与焦油坑（Honeypot/Tarpit）、Egress 出口杀伤链阻断与 `ferry-ctl drill` 紫军自检 |
| 13 | [全链路可观测性与深度排障架构设计](docs/13-observability-and-tracing-design.md) | Ingress/Egress 统一黑匣子（`FlightRecorder`）、多层级联追踪与防环路、RFC 9209 `Proxy-Status` / W3C `Server-Timing`、X 光透视、受控 Live Tap 与 `ferry-ctl trace/trace-token/tap` |
| 14 | [AI Agent 网关架构设计：Prompt DLP、TPM/RPM 配额与多模型 Failover](docs/14-ai-agent-gateway-dlp-and-failover.md) | 出境敏感数据防泄漏（Luhn/Mod11-2 数学校验 + 原位脱敏 + `ferry-audit` WORM 哈希链）、双桶 Token 回冲限流与跨厂商优先级自动 Failover |
| 15 | [生产级运行时增强：连接池、控制面 RBAC、Shadow Diff、WebSocket、L4、动态压缩与路径规范化](docs/15-production-runtime-rbac-l4-and-mirror.md) | `HttpKeepAlivePool` 连接池、`:9090` 四角色 RBAC、`ferry-mirror` 主影比对、WebSocket `101 Upgrade`、L4 TCP/UDP 流代理、`Zstd`/`Brotli`/`Gzip` 压缩与 `merge_slashes` 防绕过路径规范化 |
| 16 | [长连接治理与 `ferry-conn` 架构设计（单节点 5 万级基线）](docs/16-long-connection-and-ferry-conn-design.md) | 50K 甜点位选型、`SocketTuner` 保活、四级水位 `ConnAdmission`、`DashMap` 实时连接表与秒级踢流、`ManagedRelay`（WebSocket/SSE/CONNECT/L4）及 `DrainCoordinator` 优雅排空 |
| 17 | [多维流量与设备指纹治理架构设计（`crates/ferry-fingerprint`）](docs/17-traffic-and-device-fingerprinting-design.md) | `PrefixedStream` 零拷贝 `ClientHello` 嗅探（Ingress TLS + Egress `CONNECT` 零解密）、`JA3`/`JA4`/`JA4H`、UA/TLS 伪装与域前置检测、`fp.*` DSL 与按 `JA4` 限流 |
| 18 | [`crates/ferry-tls` 统一 TLS、本地 PKI、双向 mTLS 与 HTTPS 回源治理架构设计](docs/18-zero-config-tls-and-local-ca-design.md) | 独立 `ferry-tls` Crate：纯 Rust `ring` ECDSA P-256 本地 Root CA 与动态按需 SNI、X.509 到期盘点与 Prometheus 预警、入站/出站 mTLS、`scheme = "https"` 加密回源与 `ferry-ctl cert` 四板斧 |
| 19 | [终端与全栈出站治理架构设计：SOCKS5 多协议复用、本机进程归属识别与按域名 Selective MITM DLP](docs/19-workstation-egress-socks5-process-and-mitm-dlp.md) | `:1080` SOCKS5 与 `protocol = "auto"` 单端口多协议嗅探、macOS `libproc`/Linux `/proc` + 32-PID MRU 本机进程归属（`Cursor(4182)`/`proc.*` DSL）、Apple 硬豁免按域名 Selective MITM 与 AI Prompt DLP 原位脱敏 |

### 运维排障手册（Runbooks）

| 域 | 手册 | 覆盖场景 |
| :--- | :--- | :--- |
| Ingress | [Ingress 链路排障手册](docs/runbook-ingress-troubleshooting.md) | 400 非法路径、403 WAF/ACL/DLP/指纹拦截、404 路由未命中、421 域前置、429 限流/TPM/挑战、502/503/504 上游/连接上限/摘流与多层 Ingress 级联排障 |
| Egress | [Egress 链路排障手册](docs/runbook-egress-troubleshooting.md) | 407 代理鉴权、403 策略/域名/端口/反 SSRF 拦截、IPv6 字面量、502/504 DNS 与 `ProxyChain` 父代理故障、外泄审计统计与多层 Egress 隧道排障 |
| 双域通用 | [`Server-Timing` 与黑匣子耗时拆账排障指南](docs/runbook-trace-and-timing-analysis.md) | 五段式耗时拆账法、HTTP/HTTPS `CONNECT` X 光染色实操、真实 `Server-Timing` 逐项解读、各阶段飙升根因速查表、多跳专线 RTT 计算与三种可视化看图方式 |

---

## 当前状态

代码仓库 `/opt/src/github.com/TeaOSLab/ferry` 已正式发布 **`v0.1.0`（20 Crates + 3 Binaries：`ferry`、`ferry-ctl`、`ferry-fw`）**，已完成落地：
- **双域对称、四层统一数据面、独立 `ferry-tls` 与 5 万级长连接底座**：**`ferry-tls` 统一 TLS 与本地 PKI 引擎**（零 `openssl` 依赖自动签发 Local Root CA 与按需 SNI 开启 `:8443` HTTPS、全站证书到期剩余天数盘点、入站/出站双向 mTLS 与 `scheme = "https"` 加密回源）、`ferry-ingress`（HTTP/1.1、HTTP/2、WebSocket `101 Upgrade`、`merge_slashes` 路径防绕过规范化）+ `ferry-upstream`（两级 GSLB / `BLACKHOLE` / `priority_failover`）、`ferry-egress` + `ferry-escaper`（`HTTP CONNECT` / 明文 HTTP / IPv6 / 反 SSRF / 多跳 `ProxyChain`）、L4 TCP/UDP 透明流代理（`[streams.*]` + `PROXY protocol v1`）、**`ferry-conn` 单节点 5 万级长连接治理引擎**（`SocketTuner` 保活、四级并发准入 + 85% 软水位、`ConnRegistry` 实时在途流量表与 `ferry-ctl conn kill/drain` 精准强杀/优雅摘流）、共享 LIFO `HttpKeepAlivePool` 连接池及 `Zstd`/`Brotli`/`Gzip` 动态压缩。
- **多维流量/设备指纹、AI Agent 安全、红蓝对抗与合规审计**：**`ferry-fingerprint` 被动指纹引擎**（`PrefixedStream` 零拷贝 `ClientHello` `JA3`/`JA4`、Egress `CONNECT` 零解密首包嗅探、HTTP `JA4H`、UA/TLS 伪装与 `421` 域前置阻断、`fp.*` DSL 与按 `JA4` 限流）、`ferry-waf` 评分引擎、4 级战时安全态势（`SecurityPosture` 0ms 原子切换）、欺骗蜜罐与焦油坑（`HoneypotPlugin`）、`ferry-ctl drill` 紫军自检、Prompt / 敏感数据出境 DLP（`block`/`mask`/`audit_only` 联动 `ferry-audit` SHA-256 WORM 哈希链与 ICAP）及双桶 TPM/RPM Token 回冲限流。
- **全链路可观测、流量镜像与生产控制面**：`ferry-trace`（500 条环形 `FlightRecorder`、`Safe`/`Verbose` RFC 9209 `Proxy-Status`、W3C `Server-Timing`、`ferry-ctl trace / trace-token / tap` 实时流式抓包）、`ferry-mirror`（多目标流量镜像与零延迟异步 Shadow Diff）、内嵌三视图 Dashboard（`:9090` + 四角色 RBAC + `/ping` `pong\n`/`draining\n` 探针）、GitHub Actions CI 与 `airdb/rustbox` 双架构静态 musl 容器部署。
