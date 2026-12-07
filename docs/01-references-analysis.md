# 01. 参考项目深度拆解与取舍矩阵

Ferry 的设计并非闭门造车，而是对四个在各自细分领域极其出色的开源项目进行横向解构与基因重组。

---

## 1. 四大参考项目画像

### 1.1 GoEdge（TeaOSLab）—— 分布式 CDN & WAF 规模化样板

- **语言与形态**：Go（1.22），多仓库协同（`EdgeCommon` / `EdgeAPI` / `EdgeAdmin` / `EdgeNode` / `firewall-server` / `toa`）。
- **核心亮点**：
  1. **清晰的三面解耦**：`EdgeAdmin`（UI）→ gRPC → `EdgeAPI`（控制面 + MySQL）← gRPC → `EdgeNode`（边缘数据面），契约全部收敛在 `EdgeCommon` 的 163 个 Protobuf 定义中。
  2. **完整的 CDN 业务深度**：集群/节点管理、多级缓存（内存 + 磁盘文件 + Pebble KV/SQLite 索引 + Range 分片缓存）、多云 DNS 自动调度、ACME 证书、健康检查、访问日志异步队列上报。
  3. **生产级安全落地细节**：独立 `firewall-server` 守护进程通过 HTTP 暴露 `nftables`/`firewalld` 操作实现权限隔离；附带 `toa` 内核模块解决四层转发真实源 IP 透传问题。
- **痛点与可改进之处**：
  - 部署门槛偏重（强依赖 MySQL，多进程初始化复杂），不适合单机/轻量边缘场景。
  - 数据面核心请求处理（如 `http_request.go` 超过 2000 行）过程式耦合较重，缺少统一的插件管线抽象。
  - Go 语言在大规模高并发连接与大内存缓存场景下仍需对抗 GC 延迟抖动。

### 1.2 VEY（VEY-OSS/vey，原字节 G3）—— 企业级多协议内核与极致抽象

- **语言与形态**：Rust（Tokio 异步生态），模块化 Cargo Workspace（`vey-proxy` / `vey-gateway` / `vey-keyless` / `vey-statsd` / `vey-bench`）。
- **核心亮点**：
  1. **三段式正交架构**：严格分离 `Server`（入口监听与协议解析）、`Policy/User/Audit`（鉴权、ACL、DPI、ICAP 审计）与 `Escaper`（出口连接抽象）。
  2. **强大的 `Escaper` 出口编排**：支持直连（固定出口 IP 池）、父级 HTTP/SOCKS5 代理、多跳级联（`route`/`comply`）、按域名/请求头/用户上下文动态选择出口。
  3. **安全与极致性能工程**：支持 Cloudflare 协议兼容的 **Keyless TLS**（私钥与边缘解耦）、TLS/TLCP 审计、eBPF 辅助 UDP 会话跟踪、`mimalloc` 与 PGO 编译优化。
- **痛点与可改进之处**：
  - 定位偏底层基础设施，配置复杂度高，缺少开箱即用的 Web 控制台。
  - 缺少 CDN 场景所需的 HTTP 缓存体系与多节点集中管控控制面。

### 1.3 Pingap（vicanso/pingap）—— 现代云原生反向代理工程范本

- **语言与形态**：Rust，基于 Cloudflare **Pingora** 框架构建，Cargo Workspace 模块化拆分（`pingap-config` / `pingap-plugin` 等）。
- **核心亮点**：
  1. **内存安全与高吞吐底座**：直接复用 Pingora 经过大规模生产验证的多线程异步 HTTP/1/2/gRPC 引擎。
  2. **优雅的声明式模型与插件管线**：统一抽象 `basic / servers / locations / upstreams / plugins / certificates / storages`，30+ 内置插件按路由有序编排执行。
  3. **多后端配置与零停机运维**：支持本地 TOML/KDL/HCL、etcd、Docker Labels；常规变更内存**热重载（Hot Reload）**，端口变更通过 **Socket Handover 平滑重启**；提供 `-t` 启动前配置预检与 Nginx/Caddy 导入工具。
  4. **零外部依赖的内嵌管理与观测**：单二进制内嵌 Web UI，并自带近 15 分钟实时流量/状态码/延迟看板，无需部署 Prometheus 即可排障。
- **痛点与可改进之处**：
  - 偏重单机 HTTP 反向代理，缺乏大规模分布式 CDN 集群协同与全局调度。
  - 缺少深度 WAF 规则引擎、系统防火墙联动及四层复杂出口路由（如透明代理/多跳 Escaper）。

### 1.4 Gately（wangwanjie/gately）—— 极致开箱即用的全能边界网关

- **语言与形态**：Go，单二进制 All-in-One 边界网关（面向 Homelab / NAS / VPS）。
- **核心亮点**：
  1. **Local-First 单二进制体验**：零遥测、纯本地配置、跨平台（Linux/macOS/Windows/Docker/OpenWrt），开箱即得完整边界能力。
  2. **单端口多协议复用**：单个 443 端口基于 SNI、Host 与协议特征嗅探，同时分流 HTTPS、SSH、RDP 等四层/七层流量。
  3. **开箱即用的纵深安全**：每站点集成 Coraza WAF（OWASP CRS v4）+ 自动扫描探测识别 + 直连 `nftables`/`iptables` 封禁；内置 Authelia 级别的身份认证网关（TOTP / Passkey / OIDC / Forward Auth）。
  4. **实用网络工具链整合**：内置 ACME（HTTP-01/DNS-01）、30+ 厂商 DDNS、STUN 打洞穿透，以及外部隧道工具生命周期管理。
- **痛点与可改进之处**：
  - 架构面向单机边界，不具备分布式多节点集群同步与大规模 CDN 边缘缓存能力。

---

## 2. 能力对比与 Ferry 融合取舍矩阵

| 架构维度 | GoEdge | VEY (G3) | Pingap | Gately | **Ferry 的设计取舍** |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **核心语言与运行时** | Go | Rust (Tokio) | Rust (Pingora) | Go | **Rust 数据面（Pingora/Tokio 协同）**，保证低尾延迟与内存安全 |
| **部署形态** | 多组件重型集群 | 独立守护进程套件 | 单二进制 + 可选 etcd | 单二进制 All-in-One | **双模态**：单机即开即用（内嵌 UI/指标），可无痛切换集群控制面 |
| **请求处理模型** | 巨石过程函数 | Server → Audit → Escaper | 有序 Plugin Pipeline | 站点中间件 | **融合 Pingap + VEY**：七层有序 `Plugin` 管线 + 统一 `Escaper` 出口抽象 |
| **协议覆盖** | HTTP/3, TCP/UDP | 正/反/透明, SOCKS, TCP/UDP, DPI | HTTP/1/2, gRPC, h2c | HTTP/3 + 单端口协议复用 | **全协议 + 协议嗅探复用**：L4/L7 统一监听，支持单端口多协议分流 |
| **缓存体系** | 内存+磁盘+KV/Range | 无 | 基础多级缓存 | 无 | **借鉴 GoEdge**：内存热缓存 + 磁盘分层 + KV 索引 + 分片回源（Range） |
| **WAF 与防入侵** | 自研规则+挑战+IP库 | DPI / ICAP 审计 | 基础限流/IP规则 | Coraza + OWASP CRS v4 | **分层防护**：快路径 L4/IP/频控 + 规则引擎（兼容 CRS 语义）+ 人机挑战 |
| **系统防火墙联动** | `firewall-server` 隔离 | eBPF 跟踪 | 无 | 内置 nftables/iptables | **借鉴 GoEdge**：独立 `ferry-fw` 进程（Unix Socket / HTTP）实现最小权限封禁 |
| **TLS 与私钥安全** | ACME + OCSP | Keyless TLS + TLCP | ACME (RSA+ECDSA) | ACME (HTTP/DNS-01) | **ACME 自动化 + 可选 `ferry-keyless` 私钥卸载** |
| **身份认证网关** | 基础 HTTP Auth | LDAP / 脚本鉴权 | JWT / OIDC / ForwardAuth | Passkey / TOTP / OIDC | **插件化认证网关**：统一提供 ForwardAuth / JWT / OIDC / Passkey |
| **热重载与升级** | 内存配置替换 | 平滑重载 | 热重载 + Socket Handover | 动态配置生效 | **借鉴 Pingap**：配置原子热切换 + 监听变更 Socket Handover |
| **可观测性** | 上报 MySQL 聚合 | `vey-statsd` 转发 | 内嵌 15m 实时看板 | 本地日志与面板 | **双轨观测**：内置零依赖 RingBuffer 实时看板 + OTel/Prometheus 导出 |

---

## 3. 核心设计结论

Ferry 的核心差异化在于打破“**单机轻量网关**”与“**分布式企业级 CDN/代理**”之间的割裂：

1. **用 Pingap + Gately 的哲学解决“第一公里体验”**：单二进制启动、声明式配置、配置预检、内嵌 UI、零外部依赖实时监控、单端口复用与自动化 HTTPS/认证。
2. **用 VEY 的哲学打造“工业级流量内核”**：正交的 `Listener → Pipeline → Escaper` 架构、多协议与出口编排、Keyless TLS、零拷贝与高性能异步 I/O。
3. **用 GoEdge 的哲学赋予“规模化演进上限”**：通过清晰的 `ConfigStore` 与 gRPC 控制面契约，支持从 1 台节点平滑扩展至多集群 CDN、多级磁盘缓存、分布式日志与权限隔离防火墙。
