# 19. 终端与全栈出站治理架构设计：SOCKS5 多协议复用、本机进程归属识别与按域名 Selective MITM DLP

> **核心目标**：在保持 Ferry 零外部依赖、单二进制高性能与双域对称架构的前提下，补齐桌面工作站（macOS / Linux）与本地 AI Agent 全流量出站治理的三大关键拼图：
> 1. **SOCKS5 出站协议（`:1080`）与单端口多协议自动嗅探（`protocol = "auto"`）**：同时支持独立 `:1080` SOCKS5 监听与单端口首字节零拷贝分流（HTTP + `HTTP CONNECT` + `SOCKS5`），将本机桌面 App、SSH、数据库客户端与 CLI 工具的代理覆盖率从 85% 提升至 **98%+**。
> 2. **本机进程归属识别（Process Attribution）**：针对来自本机回环（`127.0.0.1` / `::1`）的出站连接，通过 macOS `libproc` 系统接口（及 Linux `/proc` 套接字 `inode` 映射）配合 **32-PID MRU 热进程快表**，零子进程开销反查源端口对应的 **`进程名(PID)`**（如 `Cursor(4182)`、`Google Chrome(891)`、`python3(9921)`），全链路贯通 `:9090` 黑匣子、`ferry-ctl tap`、`ferry-ctl conn ls/kill`、`ferry-audit` WORM 审计链与 `proc.*` 路由条件表达式。
> 3. **按域名可选的 HTTPS 解密与 Prompt DLP（Selective MITM）**：坚持**“默认全网密文直通 + Apple/证书固定服务硬豁免”**的安全基线，仅对显式命中 `mitm_domains`（如 `api.openai.com`、`api.anthropic.com`）的 TLS 隧道，复用 `crates/ferry-tls` 的 `LocalRootCa` 动态按需签发叶证书完成解密，执行 `ferry-audit` Prompt DLP（原位自动脱敏本机私钥 / AWS Key / 敏感代码或直接阻断），再经严格校验真实服务端证书的 `UpstreamTlsConnector` 重新加密发往上游，并保持 AI SSE 流式响应零缓冲透传。

> [!IMPORTANT]
> **当前落地状态（截至 `v0.2.0-alpha.2`）**：
> - **已落地可用**：**子系统三（`[egress.mitm]` 按域名 Selective HTTPS MITM + Apple 三道硬豁免护栏 + AI Prompt DLP 原位脱敏/阻断 + AI SSE 零缓冲透传 + 出站策略 `listener = "*"` 通配）**、全引擎共享 `AutoTlsRuntime`、`GET /api/tls/status` MITM 状态及 `POST /api/egress/simulate` 的 `mitm_action` 预检均已上线并通过端到端测试（实操见 [出站代理入门](guides/egress-proxy.md) 与 [Egress 配置参考](reference/egress-config.md)）。
> - **`v0.2.0` 下一阶段待实现**：**子系统一（`:1080` `protocol = "socks5"` 与 `"auto"` 单端口多协议嗅探）** 及 **子系统二（`process_attribution` 本机进程归属 `Cursor(4182)`、`proc.*` Condition DSL 与 `--process` CLI 过滤）** 处于架构设计定稿阶段，当前版本 `[egress.listeners.*] protocol` 请使用默认的 `"http_connect"`。

---

## 1. 整体数据面拓扑与三态出站分流

```mermaid
flowchart TB
    subgraph LocalMac["本机终端 / 工作站应用 (127.0.0.1 / ::1)"]
        APP1["浏览器 / Electron IDE<br/>Chrome · Cursor · Claude"]
        APP2["CLI / AI Agent 脚本<br/>python3 · node · curl"]
        APP3["原生 TCP / 开发者工具<br/>SSH · DB Client · Desktop App"]
    end

    subgraph Entry["ferry-egress 统一入口 & 进程归属"]
        LST["Egress Listener<br/>:3128 (protocol='auto' 混合端口)<br/>:1080 (protocol='socks5')"]
        PROC["ProcessResolver (ferry-conn)<br/>L1: 32-PID MRU 快表 (~15µs)<br/>L2: macOS libproc / Linux /proc<br/>=> Cursor(4182) · python3(9921)"]
        PEEK["首字节零消耗嗅探 (TcpStream::peek)<br/>0x05 => SOCKS5 (RFC 1928/1929)<br/>'A'..'Z' => HTTP / HTTP CONNECT"]
    end

    subgraph Governance["统一 6 阶段出站策略管线"]
        POL["1. 代理鉴权 (Basic 407 / SOCKS5 0x02)<br/>2. Egress Policy 匹配 (域名/端口/Geo/User/proc.*)<br/>3. 共享插件 (rate_limit / fingerprint / ip_acl)<br/>4. Anti-SSRF DNS 解析与私网/元数据 IP 阻断"]
    end

    subgraph ThreeModes["三态转发与安全检查路径"]
        M1["路径 A：明文 HTTP 正向代理<br/>DLP 扫描/脱敏 + LIFO Keep-Alive 池"]
        M2["路径 B：默认密文直通隧道 (Zero MITM)<br/>*.icloud.com / *.apple.com / SSH / 常规 HTTPS<br/>ManagedRelay + 零解密嗅探 JA3/JA4"]
        M3["路径 C：Selective MITM HTTPS DLP<br/>仅命中 mitm_domains 且未命中 bypass_domains<br/>且首字节 == 0x16 (TLS ClientHello)"]
    end

    subgraph MitmPipeline["路径 C 内部：双端 TLS + L7 AI DLP 管线"]
        SNIFF["1. PrefixedStream 先提取真实客户端 JA3/JA4"]
        CERT["2. ferry-tls AutoTlsRuntime (LocalRootCa)<br/>动态签发叶证书卸载客户端 TLS (h2 / http/1.1)"]
        DLP["3. 内层 HTTP 请求过 ferry-audit Prompt DLP<br/>mask 原位脱敏私钥/AKSK | block 403 | audit_only<br/>+ WORM 哈希链记录进程名与命中规则"]
        UPTLS["4. UpstreamTlsConnector (系统根证书严格验签)<br/>HTTPS Keep-Alive 复用 + AI SSE 零缓冲流式回传"]
    end

    APP1 & APP2 & APP3 --> LST --> PROC --> PEEK --> Governance
    Governance -->|"Plain HTTP"| M1
    Governance -->|"CONNECT / SOCKS5<br/>默认或命中 bypass_domains"| M2
    Governance -->|"CONNECT / SOCKS5<br/>命中 mitm_domains"| M3
    M3 --> SNIFF --> CERT --> DLP --> UPTLS
```

---

## 2. 子系统一：SOCKS5（`:1080`）与单端口多协议复用

### 2.1 三种监听器协议模式
`[egress.listeners.<name>]` 的 `protocol` 字段扩展为三种模式（向后 100% 兼容）：

| `protocol` 取值 | 行为说明 | 典型适用场景 |
| :--- | :--- | :--- |
| `"http_connect"`（默认） | 仅接受明文 HTTP 正向代理与 `HTTP CONNECT` 隧道 | 企业标准出口网关 `:3128` |
| `"socks5"` | 仅接受 RFC 1928 `SOCKS5`（含 RFC 1929 账密认证） | macOS 系统设置独立 SOCKS 代理 `:1080` |
| `"auto"`（别名 `"mixed"`） | `TcpStream::peek` 偷看首字节自动分流：`0x05` 走 `SOCKS5`，ASCII 大写字母（`CONNECT`/`GET`/`POST` 等）走 `hyper` HTTP 引擎 | 开发机“单端口全协议代理”（如 `:3128` 或 `:7890` 一口通吃） |

> [!TIP]
> **零拷贝协议嗅探**：`TcpStream::peek(&mut [0u8; 1])` 直接读取内核套接字缓冲区首字节而不消费字节流，不产生额外的 `PrefixedStream` 包装层开销；若收到 `0x04`（旧版 SOCKS4），直接返回明确错误码并记录黑匣子原因码 `EGR_SOCKS4_UNSUPPORTED`，避免静默超时。

### 2.2 SOCKS5 状态机与统一策略管线对齐
SOCKS5 流量**绝不绕过**现有的安全、审计与可观测管线，所有阶段与 HTTP 代理严格对齐：

1. **协商与 RFC 1929 认证（对齐 HTTP `407`）**：
   - 客户端握手 `[0x05, NMETHODS, METHODS...]`：
     - `listener.require_auth == false`：选择 `0x00 (NO AUTHENTICATION REQUIRED)`；
     - `listener.require_auth == true`：强制要求 `0x02 (USERNAME/PASSWORD)`，按 RFC 1929 (`VER=0x01`) 读取账密并校验 `listener.users`，成功后填充 `ctx.auth_user` 与 `ctx.auth_groups`；失败返回 `[0x01, 0x01]` 并写入黑匣子 `EGR_AUTH_407`（状态码记为 `407` 以便统一检索）。
2. **目标地址解析（完整覆盖 IPv4 / Domain / IPv6）**：
   - 解析 `[0x05, CMD, 0x00, ATYP, DST.ADDR, DST.PORT]`：
     - `ATYP = 0x01`：4 字节 IPv4；
     - `ATYP = 0x03`：1 字节长度 + 域名 FQDN（**防本地 DNS 污染核心**：`curl --socks5-hostname` 与 macOS 系统 SOCKS5 会直接把原始域名发给 Ferry，使域名黑白名单、Anti-SSRF 与 Selective MITM 精准生效）；
     - `ATYP = 0x04`：16 字节 IPv6；
   - `CMD = 0x01 (CONNECT)` 进入统一出站策略管线；`BIND (0x02)` / `UDP ASSOCIATE (0x03)` 标准返回 `REP = 0x07 (Command not supported)`。
3. **策略裁决到 RFC 1928 响应码（`REP`）的确定性映射**：
   - 策略拒绝 / 插件拦截 / Anti-SSRF 命中私网与云元数据 IP -> `REP = 0x02 (Connection not allowed by ruleset)`；
   - DNS 解析失败 -> `REP = 0x04 (Host unreachable)`；
   - `Escaper`（支持 `Direct` 直连与 `ProxyChain` 上游企业代理级联！）拨号超时或拒绝 -> `REP = 0x05 (Connection refused)`；
   - 拨号（或 MITM 准入）成功 -> 返回 `[0x05, 0x00, 0x00, 0x01, 0,0,0,0, 0,0]`。
4. **连接表、指纹嗅探与 Selective MITM 无缝衔接**：
   - 在 `ferry-conn` 中新增 `ConnProtocol::EgressSocks5`（`egress_socks5`），纳入 50K 四级并发水位、`IdleReaper` 空闲回收与 `ferry-ctl conn kill`；
   - 隧道建立后，若未进入 MITM，同样通过 `relay_bidirectional_managed_with_sniff` 被动提取 TLS `ClientHello` 的 **`JA3` / `JA4` / `SNI`**；若命中 `mitm_domains` 且首字节为 `0x16`，则与 `HTTP CONNECT` 共用同一套 Selective MITM DLP 引擎（若首字节不是 `0x16`，例如通过 SOCKS5 跑 SSH `SSH-2.0-...` 或数据库协议，则自动无损走 L4 `ManagedRelay` 直通）。

---

## 3. 子系统二：本机进程归属识别（`crates/ferry-conn/src/proc_attr.rs`）

### 3.1 为什么不能调 `lsof`？高性能内核查表方案
在网关每次收到请求时 `fork/exec` 外部 `lsof -i TCP:<port>` 会带来 **15~40ms** 的进程创建延迟与高 CPU 抖动，完全不可接受。Ferry 在 `crates/ferry-conn` 内置纯内存系统调用级 **`ProcessResolver`**：

1. **前置零开销短路**：
   - 仅当 `[connections] process_attribution = true`（默认 `true`）**且** `peer_addr.ip().is_loopback()`（`127.0.0.1` 或 `::1`）时触发；远端局域网/公网 IP 直接 `0ns` 返回 `None`。
   - **每条 TCP 连接仅在 `accept()` 瞬间查询一次**：结果缓存在 `ClientInfo.process` 中，同一条 Keep-Alive 连接上承载的数百次 HTTP 请求零重复系统调用，且避免了短连接关闭后查不到 Socket 的竞态。
2. **两级查找加速（`32-PID MRU 快表` + 内核接口）**：
   - **L1 热进程 MRU 快表（命中耗时 `~15 µs`）**：本机 99% 的出站连接集中于少数活跃进程（浏览器、Cursor/VS Code、常驻 Python/Node Agent）。`ProcessResolver` 维护最近成功匹配的 32 个活跃 PID 环形快表，优先仅检查这些热 PID 的 Socket FD，绝大多数并发连接在首次命中后仅需十余微秒即可返回。
   - **L2 全量内核扫描（新启动 CLI 进程首次连接 `~0.8~1.5 ms`）**：
     - **macOS (`target_os = "macos"`)**：基于 `libc` 调用 macOS `libSystem` 长期稳定的公开接口 `proc_listpids(PROC_ALL_PIDS)` -> `proc_pidinfo(pid, PROC_PIDLISTFDS)`（仅筛选 `PROX_FDTYPE_SOCKET`）-> `proc_pidfdinfo(pid, fd, PROC_PIDFDSOCKETINFO)`，精确匹配 TCP 四元组 `(local_port == peer_addr.port(), remote_port == local_addr.port())`；命中后调用 `proc_pidpath` 与 `proc_name` 获取完整可执行文件路径与进程名，并将该 PID 提升至 MRU 队首。
     - **macOS `.app` Bundle 名称智能归一**：Chromium / Electron 应用（如 Chrome、Cursor、Claude、Slack）的网络栈运行在子进程 `/Applications/Cursor.app/Contents/Frameworks/Cursor Helper.app/Contents/MacOS/Cursor Helper` 中。解析器在保留真实子进程 `pid` 与完整 `exe_path` 的同时，自动识别路径中的顶层 `<AppName>.app/Contents/` 提取主应用名，输出清晰直观的 **`Cursor(4182)`**、**`Google Chrome(891)`**，而命令行工具则输出 **`python3(9921)`**、**`curl(12045)`**。
     - **Linux (`target_os = "linux"`)**：扫描 `/proc/net/tcp` 与 `/proc/net/tcp6` 匹配源端口获取 socket `inode`，结合 MRU 快表或 `/proc/<pid>/fd/*` (`socket:[inode]`) 反查 `/proc/<pid>/comm` 与 `/proc/<pid>/exe`。
     - **其他平台 / 跨容器网络命名空间**：安全静默降级为 `None`，绝不影响数据面转发。

### 3.2 数据结构与全链路穿透展示

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct ProcessInfo {
    pub pid: u32,
    /// 归一后的可读进程/应用名，如 "Cursor", "Google Chrome", "python3", "curl"
    pub name: String,
    /// 可执行文件完整路径，如 "/Applications/Cursor.app/..." 或 "/opt/homebrew/bin/python3"
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub exe_path: Option<String>,
}

impl ProcessInfo {
    /// 紧凑展示格式：`Cursor(4182)`
    pub fn display_compact(&self) -> String {
        format!("{}({})", self.name, self.pid)
    }
}
```

进程身份将自动穿透以下 **5 个核心观测与控制界面**：

1. **`:9090` 黑匣子 (`FlightRecorder` / `/api/traces`)**：
   - `RequestTrace` 新增 `process: Option<ProcessInfo>` 字段，支持 `GET /api/traces?process=Cursor` 过滤；Web UI 请求列表与详情抽屉在 `Client IP` 旁直接展示进程徽章（悬停可看完整 `exe_path`）。
2. **`ferry-ctl tap` 实时流式抓包**：
   - 输出行直接打印进程标签：`[23:10:05] EGRESS  CONNECT api.openai.com:443 -> 200 (18.4ms) proc=Cursor(4182) ja4=t13d...`；
   - 新增 `ferry-ctl tap --process Cursor`（大小写不敏感子串匹配），专门盯防某一个应用或脚本的实时外发请求。
3. **`ferry-ctl conn ls` & `ferry-ctl conn kill` & `:9090` 在途连接表**：
   - `LiveConnSnapshot` 新增 `process: Option<ProcessInfo>`，`ferry-ctl conn ls` 表格新增 `PROCESS` 列；
   - `KillFilter` 与 `ferry-ctl conn kill --process python3` 支持按进程名亚毫秒级一键强杀某个本地失控脚本的所有在途长连接。
4. **`ferry-audit` 合规审计日志**：
   - 出境流水与 DLP 告警事件记录 `client_process`（如 `Cursor(4182)`），准确溯源“哪一个本地程序触发了敏感数据外发”。
5. **`ferry-expr` Condition DSL 条件路由引擎**：
   - 新增内置变量：
     - `proc.name`（字符串，未识别时为 `""`，如 `proc.name in ["python3", "node"]`）
     - `proc.pid`（整数，未识别时为 `0`）
     - `proc.path`（字符串，如 `proc.path contains "/Applications/Cursor.app"`）
   - 可实现**“本机应用级防火墙”**：例如禁止未知命令行脚本访问非白名单外网，或仅对特定 Agent 进程启用强审计。

---

## 4. 子系统三：按域名可选的 HTTPS 解密与 Prompt DLP（Selective MITM）

### 4.1 为什么必须是 Selective MITM？（保护 Apple 与证书固定服务）
全量无差别 HTTPS MITM 在 macOS 日常使用中会带来严重副作用：
- Apple 系统服务（`*.icloud.com`、`*.apple.com`、`*.mzstatic.com`、App Store、推送通知 APNs）、金融客户端、1Password 等启用了严格的 **Certificate Pinning（证书固定）**，一旦被代理替换证书就会立刻断网报错；
- 绝大多数日常 HTTPS 流量（看视频、拉取系统更新）并无必要解密，徒增 CPU 开销与隐私暴露面。

因此 Ferry 采用**“白名单按需解密 + 系统服务硬豁免”的三道安全闸门**：

1. **第一道闸门（默认全网直通）**：`[egress.mitm] enabled = false`（默认关闭）；即使开启，也**仅**对匹配 `mitm_domains` 的目标域名考虑解密，其余 99% 域名走零解密 L4 密文隧道（保留被动 `JA3`/`JA4` 指纹提取）。
2. **第二道闸门（`bypass_domains` 硬豁免优先）**：内置默认豁免列表 `["*.apple.com", "*.icloud.com", "*.mzstatic.com", "*.cdn-apple.com", "apple.com", "icloud.com"]`（用户可追加任意 Pinning 域名）。`bypass_domains` 优先级高于 `mitm_domains`——即便用户在测试时误写了 `mitm_domains = ["*"]`，Apple 核心系统服务也 **100% 直通不报错**。
3. **第三道闸门（首包 `0x16` 非 TLS 自动降级保护）**：在隧道返回 `200 Connection Established`（或 SOCKS5 `0x00`）后，使用 `PrefixedStream` 预读客户端首包：只有当首字节确认为 `0x16`（TLS Handshake Record）时才进入 TLS 卸载；若某应用在 443 端口发送自定义二进制协议或非 TLS 流量，利用 `PrefixedStream` 无损回退到 L4 透明转发，绝不丢包或断流。

### 4.2 共享 `ferry-tls` `LocalRootCa` 与双端 TLS + DLP 流水线

1. **全引擎共享单一 `AutoTlsRuntime` / `LocalRootCa`**：
   - 在 `FerryEngine` 初始化时构建全局唯一的 `AutoTlsRuntime`（绑定 `[tls] storage_dir`，如 `~/.ferry/tls`），同时注入 `IngressServer (:8443)`、`EgressServer (Selective MITM)` 与 `Admin (:9090)`。
   - 用户只需执行一次信任根证书：
     ```bash
     ferry-ctl cert export-ca -o ferry-local-ca.crt
     sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ferry-local-ca.crt
     ```
     即可同时信任本机 `:8443` Ingress 与 Egress Selective MITM 签发的动态域名叶证书（ECDSA P-256，有效期 365 天 ≤ Apple 398 天上限，256 条有界 `DashMap` 缓存，`0ns` 二次握手命中）。
2. **客户端 `JA3`/`JA4` 指纹无损保留**：
   - 在 `tokio-rustls` 消费客户端字节流前，先对 `PrefixedStream` 预读到的 `ClientHello` 执行 `parse_tls_client_hello`，将客户端真实的 `JA3` / `JA4` / `ALPN` 挂载到连接上下文，使得解密后的内层 HTTP 请求依然拥有真实的客户端 TLS 指纹。
3. **内层 L7 HTTP/1.1 & HTTP/2 (`h2`) 解密审查与 Prompt DLP**：
   - 客户端侧 TLS `ServerConfig` 同时通告 `ALPN = ["h2", "http/1.1"]`，通过 `hyper_util::server::conn::auto::Builder` 承载内层多路复用 HTTP 请求（完美兼容默认走 HTTP/2 的 `openai-python`、`anthropic-sdk`、Cursor 与浏览器）。
   - 每笔内层请求（如 `POST https://api.openai.com/v1/chat/completions`）：
     1. 继承外层隧道的 `ClientInfo`（含本机进程 `Cursor(4182)`、真实 `JA4`、认证用户 `auth_user`）与匹配到的 `CompiledEgressPolicy`；
     2. 执行策略挂载的 L7 请求头与请求体插件（**`DlpPlugin`**、**`LlmQuotaPlugin`**、**`WafPlugin`**）及全局 **`[audit.dlp]`**：
        - **`mode = "mask"`（推荐工作站默认）**：检测到 Prompt 中夹带 OpenAI/Anthropic Key (`sk-...`)、AWS `AKIA...`、SSH/PEM 私钥 (`-----BEGIN ... PRIVATE KEY-----`)、Luhn 银行卡号、Mod 11-2 身份证号或自定义公司代码特征正则时，**原位替换为 `[REDACTED:<RULE>]`**，自动修正 `Content-Length`，写入 `ferry-audit` SHA-256 WORM 防篡改审计链，并将脱敏后的安全 JSON 发往大模型——**既不打断日常 AI 编码对话，又彻底杜绝密钥外泄**；
        - **`mode = "block"`**：直接在内层 HTTPS 响应返回 `403 Forbidden` JSON 拦截说明，敏感字节零出境；
        - **`mode = "audit_only"`**：仅记录告警与进程归属，不改写载荷。
4. **上游严格验签加密回源与 AI SSE 零缓冲流式透传**：
   - 上游侧复用 `ferry_tls::UpstreamTlsConnector`（默认加载 macOS `/etc/ssl/cert.pem` / Linux 系统根证书库，**严格校验 `api.openai.com` 等远端真实服务端证书与 SNI**，绝不盲目跳过上游证书校验）；
   - 建立的加密上游连接按 `egress-https://<escaper>:<dst_host>:<dst_port>` 归入 `HttpKeepAlivePool` 连接池，避免连续对话重复进行跨洋 TLS 握手；
   - 上游返回的 `text/event-stream`（AI SSE 流式打字机响应）通过流式 Body 逐帧直接回传给本地客户端，**禁止整包缓冲响应体**，确保本地 IDE / Chat 客户端首字延迟（TTFT）无感知。
5. **黑匣子与 X 光可观测**：
   - `DomainTraceDetail::Egress` 新增 `mitm_decrypted: bool` 与 `protocol: String`（`"http"` | `"http_connect"` | `"socks5"`）；
   - 解密后的每一笔内层请求（含真实 Method、Path `/v1/chat/completions`、进程 `Cursor(4182)`、DLP 标签 `dlp:masked:private_key`、阶段耗时 `mitm_tls_accept` / `plugin_body:prompt_dlp` / `https_forward`）均独立记录到 `:9090` `FlightRecorder` 与 `ferry-ctl tap`（注：遵循最小隐私原则，黑匣子默认脱敏 `Authorization` 请求头且不落盘明文 Prompt 正文）。

---

## 5. 声明式配置全景示例（macOS 本机守护模板 `examples/ferry.mac.toml`）

```toml
[basic]
name = "ferry-mac-guard"
mode = "standalone"
admin_addr = "127.0.0.1:9090"

# 1. 持久化本地 Root CA（macOS 钥匙串只需信任一次，重启不变）
[tls]
auto_mode = "local_ca"
storage_dir = "/tmp/ferry-mac-tls"   # 生产本机可设为 "~/.ferry/tls"
on_demand_sni = true

# 2. 长连接水位与本机进程归属反查 (process_attribution 为 v0.2.0 规划项)
[connections]
max_global_conns = 10000
process_attribution = true

# 3. 开启被动 JA3 / JA4 / JA4H 指纹识别
[fingerprint]
enabled = true
egress_connect_sniff = true

# 4. Prompt DLP 插件：自动把误粘进 AI 对话的本机私钥 / AWS Key / Token 原位脱敏
[plugins.ai_prompt_dlp]
category = "dlp"
mode = "mask"                        # "mask" (自动脱敏放行) | "block" (403 阻断) | "audit_only"
detectors = ["api_key", "cloud_credential", "private_key", "credit_card", "cn_id", "prompt_injection"]

# 5. Egress 出站域：:3128 混合全协议端口 + :1080 标准 SOCKS5 端口 + Selective MITM
[egress.mitm]
enabled = true
mitm_domains = [
    "api.openai.com",
    "api.anthropic.com",
    "generativelanguage.googleapis.com",
    "api.deepseek.com",
]
# 硬豁免护栏（默认已内置 Apple 域名，此处可显式追加企业/金融 Pinning 域名）
bypass_domains = [
    "*.apple.com",
    "*.icloud.com",
    "*.mzstatic.com",
    "*.cdn-apple.com",
    "*.1password.com",
]

[egress.listeners.mixed_3128]
addr = "127.0.0.1:3128"
protocol = "auto"                    # 单端口同时支持 HTTP + HTTP CONNECT + SOCKS5

[egress.listeners.socks_1080]
addr = "127.0.0.1:1080"
protocol = "socks5"                  # 专供 macOS 系统设置 SOCKS5 代理槽位

[egress.escapers.direct_out]
type = "direct"
connect_timeout_secs = 10

# 策略 1：AI 大模型域名挂接 Prompt DLP 插件（配合 Selective MITM 解密脱敏）
[egress.policies.ai_apis_dlp]
listener = "*"                       # 同时作用于 mixed_3128 与 socks_1080
priority = 200
allow_domains = [
    "api.openai.com",
    "api.anthropic.com",
    "generativelanguage.googleapis.com",
    "api.deepseek.com",
]
allow_ports = [443, 80]
block_private_ips = true
plugins = ["ai_prompt_dlp"]
escaper = "direct_out"

# 策略 2：其余全网常规流量默认密文直通（Apple 服务零干扰，同时记录进程名、流量字节与 JA4）
[egress.policies.default_outbound]
listener = "*"
priority = 100
allow_domains = ["*"]
block_private_ips = true
escaper = "direct_out"
```

---

## 6. 代码落地拆分与模块改动清单

无需新增第三方 Crate（`libc` 已锁定在现有 `Cargo.lock` 中，TLS 与 PKI 完全复用 `crates/ferry-tls`），按自底向上顺序分 6 步落地：

1. **`crates/ferry-core` & `crates/ferry-expr`（进程身份模型与 DSL）**：
   - `ferry-core::context` 新增 `ProcessInfo`（`pid`, `name`, `exe_path`, `display_compact()`），挂载于 `ClientInfo.process`；
   - `ferry-expr` 新增 `proc.name`、`proc.pid`、`proc.path` 表达式求值支持与单测。
2. **`crates/ferry-conn`（本机进程归属引擎 + SOCKS5 连接协议枚举）**：
   - 新增 `src/proc_attr.rs`：实现 `ProcessResolver`（`32-PID MRU` 快表 + macOS `libproc` 套接字四元组反查与 `.app` Bundle 应用名归一 + Linux `/proc/net/tcp*` `inode` 反查）；
   - `ConnProtocol` 新增 `EgressSocks5`（`"egress_socks5"`）；`RegisterConnSpec` / `LiveConnMeta` / `LiveConnSnapshot` / `KillFilter` 增加 `process` 字段与按进程名过滤/强杀能力。
3. **`crates/ferry-config` & `crates/ferry-trace` & `crates/ferry-audit`（配置 Schema 与可观测字段）**：
   - `ConnectionsConfig` 新增 `process_attribution: bool`（默认 `true`）；
   - `EgressListenerConfig.protocol` 校验扩展支持 `"http_connect" | "socks5" | "auto" | "mixed"`；`EgressPolicyConfig.listener` 支持 `"*"` 通配绑定所有 Egress 监听器（与 Ingress `listener = "*"` 对称！）；
   - `EgressSection` 新增 `mitm: EgressMitmConfig`（`enabled`, `mitm_domains`, `bypass_domains` 默认含 Apple 核心域名，以及可选单策略 `mitm: Option<bool>` 覆盖）；
   - `RequestTrace` 与 `TapFilter` 新增 `process` 过滤与展示，`DomainTraceDetail::Egress` 新增 `protocol` 与 `mitm_decrypted` 字段；`ferry-audit` 审计记录写入 `client_process`。
4. **`crates/ferry-egress`（SOCKS5 状态机 + 单端口嗅探 + Selective MITM DLP 引擎）**：
   - 新增 `src/socks5.rs`：实现 RFC 1928 `SOCKS5` + RFC 1929 账密认证状态机及首字节 `peek` 多协议分流器；
   - 新增 `src/mitm.rs`：实现 `SelectiveMitmMatcher`（`bypass_domains` > `mitm_domains`）、首包 `0x16` 非 TLS 无损回退保护、`PrefixedStream` `JA3`/`JA4` 提取、`AutoTlsRuntime` 动态叶证书卸载、内层 HTTP/1.1 & `h2` 请求 DLP/插件管线，以及基于 `UpstreamTlsConnector` + `HttpKeepAlivePool` 的严格验签回源与 SSE 流式响应透传。
5. **`crates/ferry-proxy` & `bin/ferry-ctl`（全局 Root CA 共享、`:9090` 看板与 CLI）**：
   - `FerryEngine` 统一构建共享 `AutoTlsRuntime` 同时注入 `IngressServer` 与 `EgressServer`；
   - `:9090` 黑匣子与连接视图展示 `Process`（如 `Cursor(4182)`）与 `MITM` 标记；
   - `ferry-ctl tap --process <name>`、`ferry-ctl conn ls`（`PROCESS` 列）与 `ferry-ctl conn kill --process <name>`。
6. **示例配置与端到端集成测试（`examples/ferry.mac.toml` & E2E Tests）**：
   - 提供开箱即用的 `examples/ferry.mac.toml`；
   - 编写自动化集成测试验证：① 单端口 `auto` 同时跑通 HTTP / `CONNECT` / `SOCKS5`（含域名 `ATYP=0x03`、RFC 1929 鉴权与 Anti-SSRF 拦截）；② 本机 `127.0.0.1` 连接自动识别当前测试进程 `PID` 与进程名；③ Selective MITM 对 `mitm_domains` 自动解密并由 `DlpPlugin` 原位脱敏 `sk-...` / 私钥，而对 `bypass_domains`（`*.icloud.com`）保持 100% 原始证书零解密直通。
