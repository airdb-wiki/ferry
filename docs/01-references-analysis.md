# 01. 参考项目深度拆解与取舍矩阵

Ferry 的设计并非闭门造车，而是对六个在不同维度上久经考验的开源网络基础设施项目进行横向解构与基因重组：
- **两大业界基石**：**Nginx**（单机极致 I/O、事件驱动与全能 Web/代理范式）、**BFE**（超大规模多租户七层接入网关与精细流量治理范式）。
- **四大现代特色标杆**：**GoEdge**（分布式 CDN 与安全隔离）、**VEY**（Rust 多协议内核与 Escaper 抽象）、**Pingap**（Rust/Pingora 云原生反代工程）、**Gately**（Local-First 单二进制全能边界网关）。

---

## 1. 六大参考项目画像

### 1.1 Nginx（含 OpenResty / Stream）—— 二十年经久不衰的数据面基石

- **语言与形态**：C，Master-Worker 多进程事件驱动模型（`epoll`/`kqueue`）+ 共享内存区（Shared Memory Zone）+ 辅助进程（Cache Manager / Cache Loader）。
- **核心亮点**：
  1. **极其严谨的 11 阶段 HTTP 状态机**：从 `POST_READ`（RealIP）→ `SERVER_REWRITE` → `FIND_CONFIG` → `REWRITE` → `PREACCESS`（限流/并发）→ `ACCESS`（鉴权/ACL）→ `TRY_FILES` → `CONTENT` → `LOG`，边界清晰、可预测性强。
  2. **极致的背压、缓冲与流控工程**：`proxy_buffering` / `proxy_request_buffering`（快上游保护与慢客户端隔离）、`limit_conn` / `limit_req`（漏桶突发控制）、`limit_rate` / `limit_rate_after`（连接级带宽整形）、`sendfile` / `aio` / `directio` 零拷贝大文件优化，以及 `ngx_http_slice_module` 分片缓存。
  3. **成熟的运维语义与细节**：`proxy_next_upstream` 精细重试控制、`mirror` 流量影子复制、`subrequest`（`auth_request`）、`ssl_reject_handshake` 防扫源、信号驱动零停机热升级与 `nginx -t` 配置预检。
  4. **强大的变量与映射体系**：丰富的内置上下文变量（`$upstream_response_time`、`$ssl_protocol` 等）与 `map` 查表能力。
- **痛点与可改进之处**：
  - **动态变更能力偏弱**：开源版修改任何路由/上游都需 `reload`（派生新 Worker 进程，大配置或长连接场景下内存翻倍、连接排空周期长）；开源版 `upstream` 域名默认仅启动时解析一次，不适合动态云原生/弹性 IP 场景。
  - **C 内存安全与扩展门槛**：原生 C 模块开发门槛高、容易引入内存越界/泄漏；虽可通过 OpenResty/Lua 或 njs 扩展，但引入额外运行时与生态割裂。
  - **原生缺少控制面、WAF 与自动化**：缺少内置 ACME、开箱即用 WAF、集群集中控制面与原生实时排障 UI。

### 1.2 BFE（Baidu Front End，CNCF 项目）—— 超大规模多租户七层网关范本

- **语言与形态**：Go，源自百度日均万亿级接入转发实战，面向多租户、多机房的超大规模七层负载均衡与流量网关。
- **核心亮点**：
  1. **原生多租户隔离（`Product` 概念）**：不同于传统网关按 Host 平铺配置，BFE 以 `Product`（业务线/租户）为第一公民隔离路由表、WAF/拦截规则（`mod_block`）、可信代理 IP 字典（`mod_trust_clientip`）、Header 改写、流量染色与监控维度，杜绝“改一个业务影响全局”。同时支持 **VIP + Host 双维分流**。
  2. **两级路由 + 条件表达式引擎（Condition DSL）**：基础路由表（Host+Path 树匹配，微秒级快路径）命中 `ADVANCED_MODE` 后进入高级路由表，使用结构化条件表达式（如 `req_path_prefix_in(...) && req_header_key_in(...)`）实现复杂内容路由，无图灵完备脚本风险且易于配置校验与审计。
  3. **跨机房两级调度（GSLB + SubCluster）与过载黑洞保护**：逻辑 `Cluster` 下分多个跨 IDC/AZ 的 `SubCluster`，通过 GSLB 权重按比例调度流量；内置虚拟子集群 **`GSLB_BLACKHOLE`**，在极端洪峰或下游雪崩时可按比例精准丢弃/降级流量，防止级联雪崩。
  4. **9 回调点模块化插件与流量治理**：覆盖连接建立、TLS 握手、路由前后、转发前、响应与结束全周期（`HandleAccept` ~ `HandleFinish`）；内置 `mod_tag`（灰度染色）、`mod_trust_clientip`、`mod_redirect`、`mod_header`、`mod_block`、多节点 TLS Session Ticket Key 轮转等企业级生产能力。
- **痛点与可改进之处**：
  - **重量级企业配置心智**：配置拆分为数十个 JSON/数据文件（`host_rule.data`、`route_rule.data`、`cluster_table.data`、`gslb.data` 等），对单机/中小团队上手门槛高。
  - **专注 L7 接入转发**：缺乏 CDN 级多级磁盘缓存、L4 任意协议复用、单二进制内置 Web UI 与系统级防火墙联动。
  - **Go 运行时在极端高并发大内存下的 GC 尾延迟权衡**。

### 1.3 GoEdge（TeaOSLab）—— 分布式 CDN & WAF 规模化样板

- **语言与形态**：Go（1.22），多仓库协同（`EdgeCommon` / `EdgeAPI` / `EdgeAdmin` / `EdgeNode` / `firewall-server` / `toa`）。
- **核心亮点**：
  1. **清晰的三面解耦**：`EdgeAdmin`（UI）→ gRPC → `EdgeAPI`（控制面 + MySQL）← gRPC → `EdgeNode`（边缘数据面），契约全部收敛在 `EdgeCommon` 的 163 个 Protobuf 定义中。
  2. **完整的 CDN 业务深度**：集群/节点管理、多级缓存（内存 + 磁盘文件 + Pebble KV/SQLite 索引 + Range 分片缓存）、多云 DNS 自动调度、ACME 证书、健康检查、访问日志异步队列上报、对象存储回源。
  3. **生产级安全落地细节**：独立 `firewall-server` 守护进程通过本地接口暴露 `nftables`/`firewalld` 操作实现权限隔离；附带 `toa` 内核模块解决四层转发真实源 IP 透传问题。
- **痛点与可改进之处**：
  - 部署门槛偏重（强依赖 MySQL，多进程初始化复杂），不适合单机/轻量边缘场景。
  - 数据面核心请求处理（如 `http_request.go` 超过 2000 行）过程式耦合较重，缺少统一的插件管线抽象。

### 1.4 VEY（VEY-OSS/vey，原字节 G3）—— 企业级多协议内核与极致抽象

- **语言与形态**：Rust（Tokio 异步生态），模块化 Cargo Workspace（`vey-proxy` / `vey-gateway` / `vey-keyless` / `vey-statsd` / `vey-bench`）。
- **核心亮点**：
  1. **三段式正交架构**：严格分离 `Server`（入口监听与协议解析）、`Policy/User/Audit`（鉴权、ACL、DPI、ICAP 审计）与 `Escaper`（出口连接抽象）。
  2. **强大的 `Escaper` 出口编排**：支持直连（固定出口 IP 池）、父级 HTTP/SOCKS5 代理、多跳级联（`route`/`comply`）、按域名/请求头/用户上下文动态选择出口。
  3. **安全与极致性能工程**：支持 Cloudflare 协议兼容的 **Keyless TLS**（私钥与边缘解耦）、TLS/TLCP 国密审计、eBPF 辅助 UDP 会话跟踪、`mimalloc` 与 PGO 编译优化。
- **痛点与可改进之处**：
  - 定位偏底层基础设施，配置复杂度高，缺少开箱即用的 Web 控制台、HTTP 缓存体系与多节点集中管控控制面。

### 1.5 Pingap（vicanso/pingap）—— 现代云原生反向代理工程范本

- **语言与形态**：Rust，基于 Cloudflare **Pingora** 框架构建，Cargo Workspace 模块化拆分（`pingap-config` / `pingap-plugin` 等）。
- **核心亮点**：
  1. **内存安全与高吞吐底座**：直接复用 Pingora 经过大规模生产验证的多线程异步 HTTP/1/2/gRPC 引擎。
  2. **优雅的声明式模型与插件管线**：统一抽象 `basic / servers / locations / upstreams / plugins / certificates / storages`，30+ 内置插件按路由有序编排执行。
  3. **多后端配置与零停机运维**：支持本地 TOML/KDL/HCL、etcd、Docker Labels；常规变更内存**热重载（Hot Reload）**，端口变更通过 **Socket Handover 平滑重启**；提供 `-t` 启动前配置预检与 Nginx/Caddy 导入工具。
  4. **零外部依赖的内嵌管理与观测**：单二进制内嵌 Web UI，并自带近 15 分钟实时流量/状态码/延迟看板，无需部署 Prometheus 即可排障。
- **痛点与可改进之处**：
  - 偏重单机 HTTP 反向代理，缺乏大规模分布式 CDN 集群协同、多租户隔离、深度 WAF 与多机房 GSLB 调度。

### 1.6 Gately（wangwanjie/gately）—— 极致开箱即用的全能边界网关

- **语言与形态**：Go，单二进制 All-in-One 边界网关（面向 Homelab / NAS / VPS）。
- **核心亮点**：
  1. **Local-First 单二进制体验**：零遥测、纯本地配置、跨平台（Linux/macOS/Windows/Docker/OpenWrt），开箱即得完整边界能力。
  2. **单端口多协议复用**：单个 443 端口基于 SNI、Host 与协议特征嗅探，同时分流 HTTPS、SSH、RDP 等四层/七层流量。
  3. **开箱即用的纵深安全**：每站点集成 Coraza WAF（OWASP CRS v4）+ 自动扫描探测识别 + 直连 `nftables`/`iptables` 封禁；内置 Authelia 级别的身份认证网关（TOTP / Passkey / OIDC / Forward Auth）。
  4. **实用网络工具链整合**：内置 ACME（HTTP-01/DNS-01）、30+ 厂商 DDNS、STUN 穿透等。
- **痛点与可改进之处**：
  - 架构面向单机边界，不具备分布式多节点集群同步、多机房流量调度与大规模 CDN 边缘缓存能力。

---

## 2. 六大项目全维度对比与 Ferry 融合取舍矩阵

| 架构维度 | Nginx | BFE | GoEdge | VEY (G3) | Pingap | Gately | **Ferry 的设计取舍** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **核心语言与模型** | C (多进程事件循环) | Go (Goroutine) | Go (Goroutine) | Rust (Tokio) | Rust (Pingora) | Go (Goroutine) | **Rust 数据面（Pingora + Tokio）**：内存安全、无 GC 尾延迟、单进程多线程共享热态 |
| **部署形态** | 单机进程 | 大规模集群接入 | 多组件重型集群 | 独立守护进程套件 | 单二进制 + 可选 etcd | 单二进制 All-in-One | **双模态**：单机零依赖开箱即用（内嵌 UI/指标），无缝平滑扩展为集群控制面 |
| **多租户隔离** | 弱（server 块平铺） | **强（Product 租户域）** | 中（用户/站点维度） | 中（User/Group） | 弱 | 弱 | **借鉴 BFE**：引入 `Tenant` 隔离域（单机默认隐式 `default` 零心智，集群按租户隔离配置/WAF/指标） |
| **路由与条件引擎** | Location + `map`/`if` | **两级路由 + Condition DSL** | 站点/域名/正则 | 规则路由器 | Radix + 正则 | Host/SNI 路由 | **融合 BFE + Nginx**：快路径 Radix 树（Host/VIP/Path）+ 预编译 **Condition DSL** 与上下文 `$var` |
| **生命周期与扩展** | **11 HTTP 阶段** / Lua / njs | **9 回调点 Module** | 巨石过程函数 | Server→Audit→Escaper | 有序 Plugin 管线 | 站点中间件 | **全周期 11 钩子 + 有序 Plugin 管线 + 流式 Body 钩子**，覆盖连接/握手/路由/上游/体流/错误/日志 |
| **协议与出口编排** | HTTP/1/2/3 + Stream L4 | HTTP/1/2/3 + gRPC | HTTP/1/2/3 + TCP/UDP | **正/反/透明 + Escaper 级联** | HTTP/1/2 + gRPC | HTTP/3 + **单端口复用** | **融合 VEY + Gately + Nginx**：单端口协议嗅探 + L4/L7 统一 + `Escaper` 多出口/代理链/OSS |
| **多机房调度与容灾** | 基础 Upstream 池 | **Cluster→SubCluster GSLB + Blackhole** | 节点集群 + DNS 调度 | 路由选择出口 | Upstream 池 + 健康检查 | 基础反代 | **借鉴 BFE + Nginx**：两级 SubCluster 权重/就近调度 + 慢启动 + 熔断 + **`BLACKHOLE` 过载保护** |
| **高级流量治理** | **重试/镜像/子请求/降级** | **染色 Tag/镜像/跨区重试** | 基础回源重试 | 审计/限速 | 基础重试 | 基础转发 | **补齐生产全套**：幂等重试 + Retry Budget、流量染色（Canary）、异步镜像（Mirror）、自定义降级 |
| **背压/缓冲与限速** | **缓冲控制 + `limit_rate` + 零拷贝** | 流控/过载保护 | 基础限速 | 连接/速率限制 | 基础限流 | 基础限流 | **借鉴 Nginx**：可切换缓冲/SSE 流式透传、全链路超时矩阵、`limit_conn`/`limit_req`/`limit_rate` |
| **缓存体系** | **内存索引+磁盘+Slice分片** | 无 | **内存+磁盘+KV+Range** | 无 | 基础多级缓存 | 无 | **融合 GoEdge + Nginx Slice**：L1 内存 + L2 磁盘 KV 索引 + 分片回源 + Singleflight + SWR |
| **WAF 与防火墙** | 需第三方 ModSecurity | `mod_block`/WAF 模块 | 自研 WAF + **`firewall-server`** | DPI/ICAP 审计 | 基础 IP/限流 | **Coraza CRS v4** + nftables | **纵深隔离**：快路径 + CRS 语义规则引擎 + 挑战 + 独立特权 **`ferry-fw`**（Unix Socket + nftables） |
| **TLS 与密钥安全** | **`ssl_reject_handshake`** / 手动证书 | **Ticket Key 轮转** / 国密 | ACME + OCSP | **Keyless TLS** + TLCP | ACME (RSA+ECDSA) | ACME (HTTP/DNS-01) | **ACME 自动化 + `ssl_reject_handshake` + 集群 Ticket 轮转 + 可选 `ferry-keyless`** |
| **零停机重载** | `reload` 派生新 Worker | 模块热加载 | 内存配置替换 | 平滑重载 | **热重载 + Socket Handover** | 动态生效 | **融合 Pingap + Nginx**：热数据 `ArcSwap` 毫秒无损切换 + 冷端口变更 Socket Handover + 动态 DNS 刷新 |
| **可观测性与 UI** | 日志 + stub_status | 丰富指标 + LogID | MySQL 报表 | `vey-statsd` | **内嵌 UI + 15m 看板** | 本地 UI + 日志 | **双轨观测**：零依赖内嵌 15m RingBuffer 看板 + Prometheus/OTel/ClickHouse + `RequestID/Tag` 追踪 |

---

## 3. 核心架构诊断：对比 Nginx 与 BFE 后补齐的关键拼图

在初始融合 GoEdge、VEY、Pingap、Gately 之后，引入 **Nginx** 与 **BFE** 两位工业级标杆进行复盘，暴露出此前架构中必须补齐的 **六大生产级拼图**：

1. **租户隔离域（Tenant / Product）与 VIP 路由**（来自 BFE）：避免集群规模扩大后配置、可信代理 IP、WAF 与监控相互污染。
2. **结构化 Condition DSL 与上下文变量系统**（来自 BFE + Nginx）：避免路由和插件逻辑退化为硬编码或危险正则，实现声明式、可审计、可静态预检的复杂流量匹配。
3. **两级跨机房负载均衡（SubCluster / GSLB）与 `BLACKHOLE` 过载保护**（来自 BFE）：使 Ferry 不仅能做“多节点边缘缓存”，也能胜任“多机房核心七层接入网关”。
4. **背压缓冲切换、带宽整形与全链路超时矩阵**（来自 Nginx）：同时兼顾传统 Web/CDN 的“慢客户端隔离与带宽限速（`limit_rate`）”和现代 AI/SSE/gRPC 服务的“零缓冲实时流式透传”。
5. **企业级流量治理原语**（来自 Nginx + BFE）：安全重试（幂等性边界与 Retry Budget）、流量染色（Canary Tag）、异步流量镜像（Mirror）与内部错误降级。
6. **生产级 TLS 与动态上游治理细节**（来自 Nginx + BFE）：`ssl_reject_handshake` 防扫源、多节点 TLS Session Ticket Key 自动轮转、动态 DNS 定期刷新与两阶段 `GOAWAY` 优雅排空。

上述新增能力已分别沉淀在 [07. 路由、条件引擎与高级流量治理设计](07-traffic-governance-and-routing.md) 与 [08. 性能工程、背压流控与核心协议规范](08-performance-reliability-and-protocols.md) 中，并反哺至总体架构、数据面、安全与控制面文档。
