# Ferry

> **渡轮（Ferry）**：下一代高性能、双模态（单机开箱即用 / 分布式集群可扩展）统一边缘网关、CDN 与安全代理平台。

Ferry 融合了四大开源网络基础设施项目的核心设计哲学：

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
| 01 | [参考项目深度拆解与取舍矩阵](docs/01-references-analysis.md) | 拆解 GoEdge、VEY、Pingap、Gately 的架构亮点与短板，明确 Ferry 的融合策略 |
| 02 | [总体架构设计](docs/02-architecture.md) | 单机/集群双模态拓扑、核心进程拆分、分层职责与端到端流量/控制流 |
| 03 | [数据面核心设计](docs/03-data-plane-design.md) | 协议复用监听器、Plugin 生命周期管线、Escaper 出口编排、多级缓存与零停机重载 |
| 04 | [安全与 WAF 架构设计](docs/04-security-and-waf.md) | 规则引擎与 CRS、人机挑战/CC 防护、内置认证网关、Keyless TLS、`ferry-fw` 隔离与 TOA |
| 05 | [控制面、配置与可观测性设计](docs/05-control-plane-and-config.md) | 统一声明式 Schema、多存储后端、gRPC 增量同步、ACME/DNS 自动化与内嵌 UI/Metrics |
| 06 | [技术栈选型、目录结构与演进路线](docs/06-tech-stack-and-roadmap.md) | Rust/Go 选型权衡、Cargo Workspace 规划与 MVP → 集群化的四阶段路线图 |

---

## 当前状态

目前处于 **架构设计与 RFC 文档阶段**。完成文档评审并确认技术栈与首期边界后，将按 [演进路线图](docs/06-tech-stack-and-roadmap.md) 启动 Phase 1（MVP）代码骨架建设。
