# Ferry

> **Ferry**：双模态（单机开箱即用 / 分布式集群可扩展）、双域隔离（**Ingress 入站反向代理网关** + **Egress 出站正向安全代理**）的高性能统一边缘网关与安全代理平台。

Ferry 在同一二进制内包含两个职责完全独立的业务域，你可以**只用其中之一**，也可以同时启用。阅读文档前请先按流量方向选择入口：

## 按流量方向快速进入

### 方向 A：Ingress 入站域（外部客户端 → 访问你的服务）
适用场景：反向代理、API 网关、零配置/静态 HTTPS 卸载、双向 mTLS、多租户路由、多级缓存、两级 GSLB 与大模型多上游 Failover（对标 Nginx / BFE / `g3tiles`）。

- **动手入门**：[本地跑通首条路由](docs/guides/quickstart.md) → [接入上游源站](docs/guides/reverse-proxy.md) → [开启双向 TLS (mTLS)](docs/guides/mtls.md) → [缓存隔离验收](docs/guides/cache.md)
- **查阅与排障**：[Ingress 配置参考](docs/reference/ingress-config.md) · [Ingress 状态码与阶段手册 (`ING_*`)](docs/reference/ingress-stages-and-reason-codes.md) · [Ingress 链路排障手册](docs/runbook-ingress-troubleshooting.md)

### 方向 B：Egress 出站域（你的服务 / Agent / 工作站 → 访问外部互联网）
适用场景：正向代理、`HTTP CONNECT` 隧道、407 代理鉴权、出网域名/端口白名单、反 SSRF 私网与云元数据阻断、多级 `ProxyChain` 级联、按域名 Selective MITM + AI Prompt DLP（对标 `g3proxy` / 企业出口安全网关）。

- **动手入门**：[出站代理、反 SSRF 与 Prompt DLP 实操](docs/guides/egress-proxy.md) → [AI Agent 出口边界评审](docs/guides/agent-egress.md)
- **查阅与排障**：[Egress 配置参考](docs/reference/egress-config.md) · [Egress 状态码与阶段手册 (`EGR_*`)](docs/reference/egress-stages-and-reason-codes.md) · [Egress 链路排障手册](docs/runbook-egress-troubleshooting.md)

### 公共运维、发布与跨域分诊（双域共用底座）
- **变更与上线**：[预检、热重载与回滚](docs/guides/reload.md) → [生产灰度、观测与回退](docs/guides/rollout.md)
- **分诊与参考**：[按症状故障分诊](docs/guides/triage.md) · [`Server-Timing` 耗时拆账指南](docs/runbook-trace-and-timing-analysis.md) · [网络延迟与路由排查手册](docs/runbook-network-latency-troubleshooting.md) · [公共配置、Condition DSL 与 `:9090` API 参考](docs/reference/config-and-dsl.md)

> **阅读约定**：操作指南单独列出实验前提、预期结果和退出步骤；参考手册按 Ingress、Egress 与公共底座分册编写；编号 01–23 的设计档案保留原有编号以便查阅架构演进历史，其中的设计目标、容量基线和路线图需结合实际版本与部署环境验证；尚未（或仅部分）落地的 RFC 在文首以“当前落地状态”标注。

---

## 文档分类目录

### 1. Ingress 入站域专册（反向代理 · API 网关 · CDN · 双向 mTLS）

| 类别 | 文档 | 核心内容 |
| :--- | :--- | :--- |
| 操作指南 | [本地入门：跑通第一条路由](docs/guides/quickstart.md) | 零外部依赖在本地编译、预检并验证管理面 `/ping` 与首条直返路由 |
| 操作指南 | [反向代理：让请求到达上游](docs/guides/reverse-proxy.md) | 接入独立上游源站，对比直连、代理与直返三条路径 |
| 操作指南 | [双向 TLS（mTLS）：客户端验签与加密回源](docs/guides/mtls.md) | 演练入站 `require`/`optional` + 按证书 CN 授权、防伪造身份头清洗、出站 mTLS 回源与双 CA 无损轮换 |
| 操作指南 | [缓存验收：如何证明用户拿到了正确的内容](docs/guides/cache.md) | 验证公共复用、语言/租户隔离、主动失效与陈旧窗口计算 |
| 参考手册 | [Ingress 入站域配置参考手册](docs/reference/ingress-config.md) | `[ingress.listeners.*]`（含 TLS/mTLS/`slash_mode`）、`[ingress.tenants.*]`、`[ingress.routes.*]`、`[ingress.upstreams.*]`、`[ingress.dns.*]`、`[ingress.keyless]`、`[certificates.*]` 与 `[storages.*]` 全字段定义 |
| 参考手册 | [Ingress 入站域任务阶段与状态码参考手册](docs/reference/ingress-stages-and-reason-codes.md) | 纯入站 `ING_*` 五大类状态码、WebSocket/SSE `close_reason`、入站 8 阶段 `StageSpan` 对照与 `stage + reason` 定责案例 |
| 排障手册 | [Ingress 链路排障手册](docs/runbook-ingress-troubleshooting.md) | TLS/mTLS 握手直接断开、400/421 路径与域前置、403 WAF/ACL/指纹、404 路由未命中、429 限流/TPM、502/503/504 上游与多层 Ingress 级联排障 |

---

### 2. Egress 出站域专册（正向代理 · 反 SSRF · ProxyChain · Selective MITM DLP）

| 类别 | 文档 | 核心内容 |
| :--- | :--- | :--- |
| 操作指南 | [出站代理入门：跑通正向代理、反 SSRF 与 Prompt DLP](docs/guides/egress-proxy.md) | 纯 Egress 配置启动、`/api/egress/simulate` 免流量预检、域名白名单、反 SSRF `169.254.169.254` 阻断与 Prompt 密钥自动脱敏 |
| 操作指南 | [Agent 出口：谁能阻止一次误发](docs/guides/agent-egress.md) | 梳理沙箱、Agent 宿主与外部工具三类出口控制边界及合成数据验收依据 |
| 参考手册 | [Egress 出站域配置参考手册](docs/reference/egress-config.md) | `[egress.listeners.*]`、`[egress.policies.*]`、`[egress.escapers.*]`（`direct`/`interface`/`proxy_chain`/`deny`）、`[egress.dns.*]` 与 `[egress.mitm]`（Apple 三道硬豁免护栏、`cert_agent` 远端签发）全字段定义 |
| 参考手册 | [Egress 出站域任务阶段与状态码参考手册](docs/reference/egress-stages-and-reason-codes.md) | 纯出站 `EGR_*` 五大类状态码、隧道 `close_reason`、明文/密文/Selective MITM 三条路径阶段对照与多跳父代理（Peer）定责案例 |
| 排障手册 | [Egress 链路排障手册](docs/runbook-egress-troubleshooting.md) | 407 代理鉴权、403 域名/端口/反 SSRF/Prompt DLP 拦截、Selective MITM 根证书信任与 Apple 硬豁免验证、IPv6 字面量、502/504 DNS 与 `ProxyChain` 故障 |

---

### 3. 公共底座、发布与跨域排障（Shared Platform）

| 类别 | 文档 | 核心内容 |
| :--- | :--- | :--- |
| 操作指南 | [变更演练：预检、热重载与回滚](docs/guides/reload.md) | 验证 `--test` 拒绝错误引用、`SIGHUP` 热切换与已知可用配置回退 |
| 操作指南 | [生产发布：灰度、观测与回退](docs/guides/rollout.md) | 建立对照组判断 5xx 差值并按固定顺序执行生产回退 |
| 操作指南 | [故障分诊：从症状找到手册](docs/guides/triage.md) | 先区分 Ingress 与 Egress 方向，再按 HTTP 状态码或延迟症状进入对应专册 |
| 参考手册 | [公共底座配置、Condition DSL 与控制面接口参考](docs/reference/config-and-dsl.md) | 全局底座块（`[admin]`/`[tls]`/`[connections]`/`[fingerprint]`/`[trace]`/`[audit]`/`[streams.*]`）、插件列表、标注适用域的 Condition DSL 字典、`X-Ferry-Trace` `0..4` 与 `:9090` RBAC 权限表 |
| 参考手册 | [任务生命周期阶段与状态码总导航](docs/reference/task-stages-and-reason-codes.md) | `ING_*` 与 `EGR_*` 双专册分流入口、RFC 9209 `Safe`/`Verbose` 公共脱敏规则与跨两域 `trace_id` 关联机制 |
| 排障手册 | [`Server-Timing` 与黑匣子耗时拆账排障指南](docs/runbook-trace-and-timing-analysis.md) | 五段式耗时拆账法、HTTP/HTTPS `CONNECT` X 光染色实操、各阶段飙升根因速查表与跨跳专线 RTT 计算 |
| 排障手册 | [网络延迟与路由路径排查手册](docs/runbook-network-latency-troubleshooting.md) | 物理 RTT/抖动/丢包判定基线、`mtr`/ASN/非对称路由与 `ss -ti` 实操，以及 Ingress（Client IP ↔ 服务器）与 Egress（代理宿主机 ↔ 目的 IP）分段排查法 |
| 参考手册 | [全球主流国家与大洲网络延迟参考矩阵](docs/reference/global-network-latency-matrix.md) | 全球 16 大核心枢纽 16×16 双向 RTT 矩阵、8×8 大洲宏观矩阵、跨洋海缆拓扑、跨境专线/公网/绕路警戒线与云厂商 Region 映射 |
| 参考手册 | [`1.1.1.1` vs `8.8.8.8` 深度对比与 EDNS / ECS 原理解析](docs/reference/dns-1111-vs-8888-and-edns.md) | 厘清 EDNS0 与 ECS（RFC 7871）差异、Cloudflare 与 Google Public DNS 全维度对比、`dig +subnet` 实操验证与 Ferry Egress DNS 选型 |
| 排障手册 | [TLS 大体积证书排查与架构影响分析](docs/runbook-tls-large-certificate.md) | 共享多域名（SAN）大体积证书成因、Go/`rustls`/OpenSSL 握手上限核验、PMTU 黑洞与 MITM 代理架构影响及四步排查法 |

---

### 4. 架构设计演进档案（RFC 01–23）

| 编号 | 所属域 | 文档 | 核心内容 |
| :--- | :--- | :--- | :--- |
| 01 | 总体与双域 | [参考项目深度拆解与取舍矩阵](docs/01-references-analysis.md) | 横向拆解 Nginx、BFE、GoEdge、VEY、Pingap、Gately 六大标杆的架构亮点与取舍 |
| 02 | 总体与双域 | [总体架构设计](docs/02-architecture.md) | 单机/集群双模态拓扑、核心进程拆分、五层正交分层与架构不变量 |
| 03 | 总体与双域 | [数据面核心设计](docs/03-data-plane-design.md) | 协议复用监听器、插件管线、Escaper 出口编排、多级缓存与零停机重载 |
| 04 | 公共安全 | [安全与 WAF 架构设计](docs/04-security-and-waf.md) | 租户隔离防护、CRS 评分引擎、人机挑战、内置认证、TLS 防扫源与 `ferry-fw` |
| 05 | 控制面 | [控制面、配置与可观测性设计](docs/05-control-plane-and-config.md) | 声明式 Schema、多存储后端、配置映射与内嵌 UI/Metrics |
| 06 | 总体与双域 | [技术栈选型、目录结构与演进路线](docs/06-tech-stack-and-roadmap.md) | Rust 选型权衡、Cargo Workspace 规划与演进路线图 |
| 07 | **Ingress** | [路由、条件引擎与高级流量治理设计](docs/07-traffic-governance-and-routing.md) | BFE 风格多租户（Tenant/VIP）、Condition DSL、两级 GSLB/SubCluster、`BLACKHOLE` 与重试/镜像 |
| 08 | 总体与双域 | [性能工程、背压流控与核心协议规范](docs/08-performance-reliability-and-protocols.md) | 缓冲/SSE 流式切换、全链路超时矩阵、带宽整形与性能基线 |
| 09 | 公共安全 | [合规与审计架构设计](docs/09-compliance-and-audit.md) | PII 脱敏、WORM 防篡改哈希链、ICAP 外审与控制面三权分立 |
| 10 | 总体与双域 | [Ingress / Egress 双域对称架构设计](docs/10-ingress-egress-and-policy-architecture.md) | `ferry-ingress`/`ferry-upstream` 与 `ferry-egress`/`ferry-escaper` 彻底解耦与双视图 Dashboard |
| 11 | 控制面 | [品牌视觉与 AGW 图标设计规范](docs/11-brand-and-icon-design.md) | AGW（Agent Gateway · Agent Going Well）`favicon.svg` 设计与配色规范 |
| 12 | 公共安全 | [红蓝对抗与攻防演练架构设计](docs/12-red-blue-exercise-design.md) | 四级战时态势（`SecurityPosture`）、蜜罐/Tarpit、出口杀伤链阻断与 `ferry-ctl drill` |
| 13 | 公共观测 | [全链路可观测性与深度排障架构设计](docs/13-observability-and-tracing-design.md) | `FlightRecorder` 黑匣子、多跳防环、RFC 9209 `Proxy-Status`、W3C `Server-Timing` 与 Live Tap |
| 14 | 双域 AI 网关 | [AI Agent 网关架构设计：Prompt DLP、TPM/RPM 配额与多模型 Failover](docs/14-ai-agent-gateway-dlp-and-failover.md) | 敏感数据防泄漏（原位脱敏 + WORM 审计链）、双桶 Token 回冲限流与多模型优先级自动切换 |
| 15 | 公共底座 | [生产级运行时增强：连接池、RBAC、Shadow Diff、WebSocket、L4 与压缩](docs/15-production-runtime-rbac-l4-and-mirror.md) | `HttpKeepAlivePool`、`:9090` 四角色 RBAC、`ferry-mirror`、WebSocket `101`、L4 TCP/UDP、动态压缩与 `merge_slashes` |
| 16 | 公共底座 | [长连接治理与 `ferry-conn` 架构设计（单节点 5 万级基线）](docs/16-long-connection-and-ferry-conn-design.md) | `SocketTuner` 保活、四级水位 `ConnAdmission`、`ConnRegistry` 秒级踢流、`ManagedRelay` 与 `DrainCoordinator` |
| 17 | 公共安全 | [多维流量与设备指纹治理架构设计（`crates/ferry-fingerprint`）](docs/17-traffic-and-device-fingerprinting-design.md) | `PrefixedStream` 零拷贝 `ClientHello` 嗅探、`JA3`/`JA4`/`JA4H`、UA/TLS 伪装与域前置检测 |
| 18 | 公共安全 / **Ingress** | [`crates/ferry-tls` 统一 TLS、本地 PKI、双向 mTLS 与 HTTPS 回源架构设计](docs/18-zero-config-tls-and-local-ca-design.md) | 纯 Rust `ring` ECDSA P-256 本地 Root CA 与动态 SNI、X.509 到期盘点、入站/出站 mTLS 与 `scheme = "https"` 回源 |
| 19 | **Egress** | [终端与全栈出站治理架构设计：SOCKS5、本机进程归属与 Selective MITM DLP](docs/19-workstation-egress-socks5-process-and-mitm-dlp.md) | `:1080` SOCKS5 与 `protocol = "auto"` 多协议嗅探、本机进程归属（`Cursor(4182)`）、Apple 硬豁免按域名 Selective MITM 与 Prompt DLP |
| 20 | 公共底座 | [扩展性架构取舍与演进规范：三层扩展梯队、`ForwardAuth` 与受控轻量 Wasm 沙箱](docs/20-extensibility-forward-auth-and-wasm-design.md) | 为何不照搬 Cloudflare Workers、重型 Wasm 四大生产陷阱、`ForwardAuth` 高性价比外接鉴权与 `--features wasm` 零 JIT 受控沙箱红线 |
| 21 | 公共安全 / **Egress** | [独立伪证书签发服务（`ferry-fcgen`）与 CA 私钥隔离架构设计](docs/21-fake-cert-generator-and-ca-isolation-design.md) | 对标 `g3fcgen` 的 `CertIssuer` 单机/集群双模态抽象、UDS/mTLS 安全传输、异步前置拉证、`Singleflight` 防击穿、`fake_cert_gen.rs` 与 `bin/ferry-fcgen` 分阶段落地 |
| 22 | 公共安全 / **Ingress** | [Ingress 远端私钥签名卸载（`ferry-keyless` / Keyless SSL）架构设计](docs/22-keyless-ssl-and-ingress-key-isolation-design.md) | 边缘 POP 零私钥落地、与 `ferry-fcgen` 双域对称边界、`rustls` 同步 `Signer` 阻塞隔离池 + 集群共享 Session Ticket 破局、防签名预言机护栏与 HSM/KMS 扩展 |
| 23 | 总体与双域 | [部署拓扑、Ingress 多维来源准入与 Egress 四类出口 IP 调度设计](docs/23-deployment-topology-and-traffic-scheduling-design.md) | 边缘/核心/出口池网络分区拓扑、Ingress 来源 IP/域名/网段/ASN/国家三级分层准入、Egress 固定 IP/固定网段/动态 IP/匿名 IP 及 ASN 属性池化调度 |

---

## 设计来源与当前代码状态

Ferry 融合了 [Nginx](https://nginx.org/)（阶段化状态机与流式/缓冲切换）、[BFE](https://github.com/bfenetworks/bfe)（多租户与两级 GSLB / Condition DSL）、[GoEdge](https://github.com/TeaOSLab)（多层缓存与隔离防火墙 `ferry-fw`）、[VEY / G3](https://github.com/VEY-OSS/vey)（`Listener → Policy/Audit → Escaper` 出站三段式抽象与阶段状态模型）、[Pingap](https://github.com/vicanso/pingap)（Rust 内存安全插件管线与热重载）及 [Gately](https://github.com/wangwanjie/gately)（单二进制开箱即用体验）六大项目的设计思想。

源码仓库 [airdb/ferry](https://github.com/airdb/ferry) 已发布 **`v0.1.0`**，当前推进至 **`v0.2.0-alpha.2`**（20 Crates + 5 Binaries：`ferry`、`ferry-ctl`、`ferry-fw`、`ferry-fcgen`、`ferry-keyless`）：

- **已落地**：Ingress 入站域、Egress 出站域（含按域名 Selective HTTPS MITM + Apple 三道硬豁免护栏 + AI Prompt DLP）、公共安全/长连接/TLS/指纹/观测底座，以及 `ferry-fcgen` 与 `ferry-keyless` 的核心链路、双域自定义 DNS 解析器和网卡出口绑定。
- **尚未落地**：`:1080` SOCKS5 与本机进程归属（[RFC 19](docs/19-workstation-egress-socks5-process-and-mitm-dlp.md)）、`ForwardAuth` 与 Wasm 沙箱（[RFC 20](docs/20-extensibility-forward-auth-and-wasm-design.md)）、Pre-TLS 五维准入与出口 IP 池化调度（[RFC 23](docs/23-deployment-topology-and-traffic-scheduling-design.md)），以及 HSM/KMS 后端与集群控制面 `ferry-control`。
