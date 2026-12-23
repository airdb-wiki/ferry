# 21. 独立伪证书签发服务（`ferry-fcgen`）与 CA 私钥隔离架构设计

> **核心目标**：在保留 Ferry「单机零配置开箱即用」体验的前提下，参考 `g3fcgen` 的进程隔离思想并结合 Ferry 纯 Rust（`rustls` + `ring`）与异步前置 SNI 嗅探优势，设计独立的动态伪证书签发服务 **`ferry-fcgen`**（`bin/ferry-fcgen`）。通过统一 `CertIssuer` 抽象实现 **单机内置（`in_process`）/ 集群外置（`remote`）双模态无缝切换**，解决企业级 Selective MITM 场景下的 **CA 私钥安全隔离、CPU 签发与 I/O 转发解耦、多节点共享扩展与故障域隔离** 四大核心问题。
>
> > **双域边界提示**：本文聚焦 **Egress 出站域** 的动态伪证书签发（隔离内部 MITM CA 私钥）；针对 **Ingress 入站域** 边缘卸载生产 HTTPS 且要求“业务私钥不出核心机房/HSM”的场景，请参阅配套设计的 [RFC 22：Ingress 远端私钥签名卸载（`ferry-keyless`）架构设计](22-keyless-ssl-and-ingress-key-isolation-design.md)。两者共享底层安全通信与签名抽象，但运行进程与私钥边界严格分离。

> [!IMPORTANT]
> **当前落地状态（截至 `v0.2.0-alpha.2`）**：
> - **已落地可用**：独立 `bin/ferry-fcgen`（UDS / TCP / mTLS 传输、有界队列、签发审计日志、`/healthz` 与 `/metrics`）、`CertAgent` 双模态签发、缓存与负缓存、`Singleflight` 合并、`on_error` 策略，以及 `ferry-ctl cert test-fcgen`。实际可用字段以 [Egress 配置参考](reference/egress-config.md) 为准。
> - **尚未落地**：HTTP/2 与 HMAC-UDP 传输（实际协议为 4 字节长度前缀 + JSON 帧）、`key_rotate_secs` / `per_cert_key` / `workers.threads`、CA `key_path` 的 `env://` 与 `file://` 引用（目前只接受普通文件路径）、后台预热续签、熔断摘除、KMS/HSM，以及按 `caller_id` 审计。
> - **可观测性差异**：代理侧 `ferry_mitm_cert_*` 计数器可从 `:9090/metrics` 抓取，但尚无延迟直方图；签发侧仅有 `ferry_fcgen_sign_requests_total` 与 `ferry_fcgen_worker_queue_depth`。
> - **安全提醒**：`ferry-fcgen` 监听 TCP 时强制 mTLS，缺少 `tls_cert_path`、`tls_key_path` 或 `client_ca_path` 会拒绝启动；仅回环地址可用 `allow_insecure_tcp = true` 开启明文调试。`v0.2.0-alpha.2` 及更早版本**没有**此强制，请自行确认配置齐全。

---

## 1. 背景与现状审视：为什么 Ferry 需要独立的 `ferry-fcgen`？

以下为立项时（`v0.2.0-alpha.1`）的状况：Ferry 已在 [RFC 18](18-zero-config-tls-and-local-ca-design.md) 与 [RFC 19](19-workstation-egress-socks5-process-and-mitm-dlp.md) 落地了按域名 Selective HTTPS MITM + AI Prompt DLP：当前由 `ferry-egress` 进程内直接调用 `crates/ferry-tls` 的 `AutoTlsRuntime`（本地 Root CA + 有界 256 条 `DashMap` 缓存）同步签发叶证书。

这套内置方案在**单机工作站 / 本地开发机 / 小规模 PoC** 场景下零配置且体验极佳，但进入**生产级企业出口集群**后，会面临四个结构性瓶颈：

1. **核心资产暴露面过大（违反最小权限原则）**：
   - 用于签发 MITM 叶证书的内部 Root / Intermediate CA 私钥是最高密级资产。一旦泄露，攻击者可签发任意站点的受信任证书。
   - `ferry` 主进程处于网络边界，直接解析外部不可信流量（HTTP/2、TLS、WAF、DLP、Wasm 等），攻击面远大于纯签发服务。将 CA 私钥直接驻留在 `ferry` 内存中，一旦数据面出现内存安全外围或逻辑漏洞，CA 私钥将直接暴露。
2. **CPU 密集型签发阻塞数据面 I/O 线程**：
   - 当前 `MitmCertResolver::resolve` 实现的是 `rustls::server::ResolvesServerCert` 同步 Trait。当并发突发大量未命中缓存的新域名（例如浏览器加载海量第三方资源、AI Agent 并发抓取多域站点、或 256 条缓存发生抖动）时，会在 Tokio I/O 工作线程内同步执行非对称密钥生成与 X.509 DER 编码签名，造成高并发下的长尾延迟抖动。
3. **多节点集群无法共享签发与私钥零下发**：
   - 生产环境通常部署数十台 `ferry` 出站代理节点。内置签发意味着必须在每台边缘节点分发并挂载敏感的 CA 私钥文件，既扩大了泄露面，也让 CA 轮换与吊销变得极其繁琐。
4. **故障域与合规审计未隔离**：
   - 金融与大型企业合规通常要求 CA 签发逻辑运行在受控隔离区（甚至对接 KMS / HSM，私钥永不落地），并保留独立的证书签发审计日志；同时升级签发策略或重启签发服务不应中断 `ferry` 正在承载的在线长连接。

---

## 2. 深度对标 `g3fcgen`：借鉴精华与针对性演进

`g3fcgen`（配合 `g3proxy`）验证了“代理主进程 + 独立伪证书签发进程”在生产环境中的可行性。Ferry 在吸收其核心架构的同时，针对其协议安全性、同步阻塞与依赖选型做了 **5 项关键演进**：

| 设计维度 | `g3fcgen`（参考基线） | `ferry-fcgen`（Ferry 演进设计） | 演进原因与收益 |
| :--- | :--- | :--- | :--- |
| **部署模态** | 强依赖独立 `g3fcgen` 进程 | **双模态统一抽象（`CertIssuer`）**：单机默认 `in_process`，集群一键切换 `remote` | 守住 Ferry 单机零配置开箱即用的底线，不增加本地开发与单机运维负担 |
| **通信传输与安全** | 明文 UDP（`UdpDgramFrontend`） | **同机默认 UDS（`0600` 权限） + 跨机默认 mTLS TCP/HTTP2**（仅隔离网段可选带 HMAC 的 UDP） | 响应报文包含**叶证书私钥**！明文 UDP 在跨机内网存在私钥被嗅探、源 IP 伪造白嫖 CA 签名及超 1500B MTU 分片丢包三大风险 |
| **握手触发方式** | `cert_agent.fetch(host)` 后动态构建 `ServerConfig` | 复用 `ferry-egress` 已有的 **`PrefixedStream` + `peek_tls_client_hello` 异步前置嗅探**，在握手前 `.await` 获取证书 | 完全绕开 `rustls::ResolvesServerCert` 同步回调限制，实现 **100% 异步无阻塞**，不卡住 Tokio Worker |
| **底层密码学栈** | 依赖 C 库 OpenSSL（`OpensslBackend`） | 复用 `crates/ferry-tls` 纯 Rust **`ring`（ECDSA P-256）**，预留 `KmsSigner`（Vault/HSM）接口 | 零 OpenSSL 外部依赖，保持极简静态二进制；P-256 签发比 RSA-2048 快 10~30 倍且证书体积更小 |
| **高并发与容错** | 本地缓存 + 超时报错 `NoFakeCertGenerated` | **有界 LRU+TTL 缓存 + `Singleflight` 并发请求合并 + 可配降级策略**（`fail_closed` / `passthrough`） | 同一新域名并发 500 条连接只发 **1 次**签发请求，彻底防缓存击穿与签发队列雪崩 |

---

## 3. 整体架构与双模态数据流拓扑

### 3.1 双模态架构总览

```mermaid
flowchart TB
    subgraph FerryProxy["bin/ferry (数据面主进程 · 零 CA 私钥持有)"]
        MITM["ferry-egress/src/mitm.rs<br/>1. PrefixedStream 嗅探 ClientHello SNI<br/>2. Apple / bypass_domains 硬豁免检查"]
        AGENT["CertAgent (crates/ferry-tls/src/cert_agent.rs)<br/>L1: 有界 LRU + TTL 缓存 (Arc&lt;CertifiedKey&gt;)<br/>L2: Singleflight 同域名并发合并"]
        TRAIT{"CertIssuer 模式"}
        INPROC["InProcessIssuer<br/>(单机/工作站默认)<br/>直接调用 fake_cert_gen.rs"]
        REMOTE["RemoteFcgenIssuer<br/>(生产集群推荐)<br/>UDS / mTLS 长连接客户端"]
    end

    subgraph FcgenService["bin/ferry-fcgen (独立伪证书签发进程 · CA 安全边界)"]
        FE["Frontend 接入层<br/>Unix Domain Socket (0600)<br/>或 mTLS TCP/HTTP2 (客户端证书鉴权)"]
        GUARD["签发安全护栏<br/>合法域名校验 · 拒绝通配符注入<br/>拒绝 bypass 域名 · 速率限制 · 独立审计"]
        POOL["CPU Worker Pool<br/>(spawn_blocking 隔离线程池)<br/>ferry-tls/src/fake_cert_gen.rs"]
        CA["受限中间 CA (Intermediate CA)<br/>支持 NameConstraints 域名范围约束<br/>或外部 KMS / Vault / PKCS#11 HSM"]
    end

    MITM -->|"async fetch(sni).await"| AGENT
    AGENT -->|"缓存未命中"| TRAIT
    TRAIT -->|"mode = in_process"| INPROC
    TRAIT -->|"mode = remote"| REMOTE
    REMOTE -->|"UDS / mTLS"| FE
    FE --> GUARD --> POOL --> CA
```

### 3.2 异步签发与双段 TLS 握手时序

得益于 Ferry 在 [RFC 17](17-traffic-and-device-fingerprinting-design.md) 与 [RFC 19](19-workstation-egress-socks5-process-and-mitm-dlp.md) 中已经落地的 `PrefixedStream` 首字节嗅探机制，`ferry-egress` 可以在**正式进入 `tokio_rustls::TlsAcceptor::accept` 之前**拿到真实 SNI 并完成异步拉证：

```mermaid
sequenceDiagram
    participant C as 下游客户端
    participant E as ferry-egress (MITM)
    participant A as CertAgent (LRU + Singleflight)
    participant F as bin/ferry-fcgen
    participant U as 上游目标服务器

    C->>E: HTTP CONNECT / SOCKS5 + TLS ClientHello (SNI)
    E->>E: PrefixedStream 嗅探真实 SNI & 校验 bypass_domains
    E->>A: fetch(sni).await
    alt L1 缓存命中 (未过期)
        A-->>E: 立即返回 Arc<CertifiedKey> (~µs)
    else L1 缓存未命中
        A->>A: Singleflight 合并同域名并发请求
        A->>F: SignRequest { host: sni, ip_sans, ttl } (UDS / mTLS)
        F->>F: 安全护栏校验 + Worker Pool (fake_cert_gen.rs) 实时签发
        F-->>A: SignResponse { cert_chain_der, leaf_key_der, not_after }
        A->>A: 写入 LRU 缓存并唤醒所有等待该 SNI 的协程
        A-->>E: 返回 Arc<CertifiedKey>
    end
    par 并行完成双段 TLS 握手
        E->>C: 以单域名伪证书完成下游 TLS 握手 (h2 / http/1.1)
    and
        E->>U: UpstreamTlsConnector (rustls + 系统根证书严格验签)
    end
    Note over C,U: 进入 ferry-audit Prompt DLP 扫描/脱敏与 SSE 零缓冲透传
```

---

## 4. 核心模块与安全机制深度设计

### 4.1 Workspace 目录与二进制拆分

保持与 `bin/ferry`、`bin/ferry-ctl`、`bin/ferry-fw` 一致的多二进制架构：

- **`crates/ferry-tls/src/fake_cert_gen.rs`**：抽离纯粹的伪证书构建逻辑（基于 `ring` ECDSA P-256 + RFC 5280 DER 编码器），同时被 `InProcessIssuer` 与 `bin/ferry-fcgen` 复用，避免两套签发代码分叉。
- **`crates/ferry-tls/src/cert_agent.rs`**：定义异步 `CertIssuer` Trait、有界 LRU + TTL 缓存、`Singleflight` 防击穿协调器，以及 `InProcessIssuer` / `RemoteFcgenIssuer` 双实现。
- **`bin/ferry-fcgen`**：独立的轻量级守护进程，**不依赖** `ferry-ingress`、`ferry-egress`、`ferry-waf`、`ferry-cache` 等任何数据面 Crate，仅依赖 `ferry-tls`、`ferry-config`、`tokio` 与 `tracing`，将攻击面与二进制体积压到最小。

### 4.2 通信协议与传输安全（为什么放弃纯明文 UDP）

| 传输方式 | 适用场景 | 安全与可靠性设计 |
| :--- | :--- | :--- |
| **Unix Domain Socket（UDS，默认推荐）** | 同机双进程部署（`ferry` 与 `ferry-fcgen` 同宿主机 / 同 Pod Sidecar） | 无网络端口暴露；通过 Linux 文件属主与 `0600` 权限隔离（不同 UID 运行）；流式传输无 1500B MTU 分片问题，延迟稳定在亚毫秒级 |
| **mTLS over TCP / HTTP2（集群推荐）** | 多台 `ferry` 共享独立的 `ferry-fcgen` 签发集群 | 双向 TLS 认证（`ferry` 必须携带有效客户端证书），防止内网任意主机冒充代理向 `ferry-fcgen` 白嫖 CA 签名；全程加密传输叶证书私钥；长连接多路复用无分片丢包 |
| **HMAC-UDP（可选兼容）** | 仅限对极简无状态协议有强诉求的隔离内网 | 若后续按需支持 UDP，必须附带 `HMAC-SHA256` 共享密钥鉴权与时间戳防重放，且仅返回 DER 紧凑编码（单张 P-256 叶证书 + 私钥约 650 Bytes，避免触发 IP 分片） |

### 4.3 证书生命周期、时钟偏移与私钥策略

1. **受限中间 CA（Intermediate CA）优先**：
   - 生产部署严禁将离线 Root CA 直接放入 `ferry-fcgen`。应由离线 Root CA 签发一张专用的 **Intermediate CA** 部署到 `ferry-fcgen`，并在 X.509 扩展中配置 **`pathLenConstraint = 0`**（禁止再签发下级 CA）及可选的 **`NameConstraints`**（白名单限定仅允许签发指定业务/AI 域名，或黑名单排除银行/政企/苹果域名）。
2. **叶证书有效期与时钟偏移容错**：
   - 支持配置短周期 `leaf_ttl_secs`（例如 `3600s` 或高频轮换场景的 `300s`，上限不超过 398 天以符合 Apple/Chrome 规范）。
   - **`not_before` 主动回拨（建议回拨 300 秒）**：生产环境中客户端宿主机与签发节点常存在数十秒时钟偏差；若 `not_before` 设为当前精确秒，极易导致客户端报 `certificate is not yet valid`。
   - **缓存提前刷新（Soft Expiry）**：`CertAgent` 在叶证书剩余寿命不足 20% 时后台异步预热续签，避免过期瞬间出现同步抖动。
3. **叶证书密钥轮换策略**：
   - 与 `g3fcgen`（OpenSSL RSA 生成慢，需每 300s 复用同一密钥对）不同，`ring` 生成一对 **ECDSA P-256** 密钥仅需 **~30 µs**。
   - `ferry-fcgen` 默认采用**按轮换周期（如 300s）刷新共享 P-256 密钥对 + 唯一随机 128-bit 序列号**（极致吞吐），同时提供 `per_cert_key = true` 选项（每张叶证书独立随机密钥，消除跨域名密钥关联）。
4. **签发护栏与防滥用**：
   - 严格校验请求域名格式（RFC 1035 / IP 字面量），**默认禁止签发泛域名（`*.com`、`*`）**；
   - `ferry-fcgen` 侧同样内置一份不可绕过的 `deny_domains`（含 Apple 证书固定域名），即使上游 `ferry` 配置失误也不会签出高危证书；
   - 每一笔签发记录结构化审计日志（`timestamp`、`caller_id`、`sni`、`serial_hex`、`not_after`、`latency_us`）。

---

## 5. 声明式配置 Schema 设计

### 5.1 `ferry.toml`（数据面配置，完全向后兼容）

```toml
[egress.mitm]
enabled = true
mitm_domains = ["api.openai.com", "api.anthropic.com"]
protect_apple_services = true

# 新增：伪证书签发代理配置（省略时默认 mode = "in_process"，保持单机零配置体验）
[egress.mitm.cert_agent]
mode = "remote"                        # "in_process" (默认) | "remote"
transport = "uds"                      # "uds" | "mtls" | "tcp"（明文，仅限调试）
endpoints = ["unix:///run/ferry/fcgen.sock"]
# 跨主机集群示例：
# transport = "mtls"
# endpoints = ["https://10.0.10.21:9443", "https://10.0.10.22:9443"]
# client_cert_path = "/etc/ferry/fcgen-client.crt"
# client_key_path  = "/etc/ferry/fcgen-client.key"
# ca_cert_path     = "/etc/ferry/fcgen-ca.crt"

timeout_ms = 500                       # 单次远端签发超时
cache_capacity = 4096                  # 代理侧 LRU 叶证书缓存上限
negative_cache_secs = 10               # 明确拒签域名的短负缓存，防重复轰炸
on_error = "fail_closed"               # "fail_closed" (安全优先，默认) | "passthrough" (可用性优先，退回密文直通)
```

### 5.2 `ferry-fcgen.toml`（独立签发服务配置）

```toml
[server]
listen = "unix:///run/ferry/fcgen.sock" # 或 "0.0.0.0:9443"（必须同时配置下方三项开启 mTLS）
# tls_cert_path  = "/etc/ferry-fcgen/server.crt"
# tls_key_path   = "/etc/ferry-fcgen/server.key"
# client_ca_path = "/etc/ferry-fcgen/clients-ca.crt"
socket_mode = "0600"                    # 仅限 UDS：限制同用户/同组访问
metrics_addr = "127.0.0.1:9444"         # 独立 Prometheus /metrics 与 /healthz

[ca]
cert_path = "/etc/ferry-fcgen/intermediate-ca.crt"
key_path  = "/etc/ferry-fcgen/intermediate-ca.key" # 普通文件路径；env:// / file:// / kms:// 尚未支持
# 可选：签发侧硬性禁止域名（双保险）
deny_domains = ["*.apple.com", "*.icloud.com", "*.gov"]

[cert_policy]
leaf_ttl_secs = 3600                    # 叶证书有效期（默认 1 小时，可下调至 300s）
not_before_skew_secs = 300              # 向前容错 5 分钟，防客户端时钟偏移
# 规划中（尚未实现，启用会被预检拒绝）：
# key_rotate_secs = 300                 # 周期轮换叶证书生成密钥
# per_cert_key = false                  # true = 每张证书独立 P-256 密钥
allow_wildcards = false                 # 默认禁止动态签发泛域名

[workers]
# threads = 4                           # 规划中（尚未实现）
max_queue_depth = 1024                  # 队列满时快速拒绝（Backpressure），防止 OOM
```

---

## 6. 部署边界与 Egress 出口 IP 调度联动

在生产集群中，Egress 侧通常按业务形态划分为 **固定出口 IP、固定出口网段、动态出口 IP、匿名出口 IP** 四类出口池。`ferry-fcgen` 的部署必须与出口调度严格解耦，守住两条核心红线：

1. **CA 私钥严禁随动态/匿名出口外漂**：`ferry-fcgen` 必须常驻**受控企业内网 / 核心安全域**（同机 UDS 或内网 mTLS）。当流量需走动态出口 IP 或匿名出口 IP（多跳 `ProxyChain`）时，Selective MITM 解密与 `ferry-fcgen` 签发必须在**可信内网第一跳 `ferry` 代理**完成，再由 `ferry-escaper` 调度至外部出口池。
2. **动态/匿名出口的 MTU 与证书校验**：动态/匿名出口更容易遇到 CDN GSLB 漂移与隧道低 MTU 导致的 PMTU 黑洞（详见 [TLS 大体积证书排查](runbook-tls-large-certificate.md)），且上游必须强制严格验签以防匿名中继劫持。

> 四类出口 IP 的完整选路算法、信誉隔离、脏 IP 自动摘除与禁止跨级 Fallback 规范，详见独立设计文档 **[RFC 23：部署拓扑、Ingress 多维来源准入与 Egress 四类出口 IP 调度设计](23-deployment-topology-and-traffic-scheduling-design.md)**。

---

## 7. 可观测性、状态码与排障对照

为对齐 Ferry 现有的 `EGR_*` 状态码、`Proxy-Status` 与黑匣子体系，新增以下可观测维度：

### 7.1 核心 Prometheus 指标

- **代理侧（`ferry`）**：
  - `ferry_mitm_cert_cache_hits_total` / `ferry_mitm_cert_cache_misses_total`
  - `ferry_mitm_cert_singleflight_merged_total`（并发合并省下的签发次数）
  - `ferry_mitm_cert_fetch_duration_seconds{mode,result}`（拉证延迟直方图）
- **签发侧（`ferry-fcgen`）**：
  - `ferry_fcgen_sign_requests_total{result="ok|denied|overloaded|error"}`
  - `ferry_fcgen_sign_duration_seconds`
  - `ferry_fcgen_worker_queue_depth`

### 7.2 常见异常与故障排查矩阵

| 观察位置 | 异常标识 / `reason_code` | 常见触发原因 | 排查与处置建议 |
| :--- | :--- | :--- | :--- |
| 黑匣子 / 任务日志 | `EGR_MITM_CERT_AGENT_UNREACHABLE` | `ferry-fcgen` 未启动、UDS 路径权限拒绝或 mTLS 证书握手失败 | 检查 `ferry-fcgen` 进程存活、`/run/ferry/fcgen.sock` 属主与 `0600` 权限，或核对 `client_cert_path` 是否过期 |
| 黑匣子 / 任务日志 | `EGR_MITM_CERT_AGENT_TIMEOUT` | `ferry-fcgen` 响应超出 `timeout_ms` 或跨机网络抖动 | 查看 `ferry_fcgen_worker_queue_depth`，适当调大 `timeout_ms` / `cache_capacity` 或增加端点 |
| 黑匣子 / 任务日志 | `EGR_MITM_CERT_GEN_FAILED` | 签发内部错误，或 `ferry-fcgen` 队列达到 `max_queue_depth` | 查看 `ferry-fcgen` 审计日志；队列满时调大 `max_queue_depth` 或增加端点 |
| 黑匣子 / 任务日志 | `EGR_MITM_CERT_DENIED` | 目标域名命中 `ferry-fcgen` 侧 `deny_domains` 或格式非法（如通配符注入） | 核对目标域名是否应加入 `ferry` 侧 `bypass_domains` 走密文直通 |
| 客户端 TLS 报错 | `certificate is not yet valid` | 客户端与 `ferry-fcgen` 宿主机时钟偏移超过 `not_before_skew_secs` | 校准 NTP 时钟，并检查 `not_before_skew_secs` 是否过小（建议 ≥ 300s） |

> [!NOTE]
> 当 `on_error = "fail_closed"`（默认）时，上述远端签发故障会直接中止 MITM 握手并返回明确 `EGR_MITM_CERT_*` 原因码，确保敏感流量不会在审计失效时被静默放行；若业务优先保障连通性，可在非强合规场景配置 `on_error = "passthrough"`，自动降级为 L4 密文直通（该连接不做 DLP 检查，黑匣子打上 `mitm:cert_err_passthrough` 标签）。

---

## 8. 分阶段实施路线图

1. **Phase 1 — 内核抽离与异步无阻塞重构（低风险、不破坏现有行为）**
   - 将叶证书动态签发逻辑规范化抽离至 `crates/ferry-tls/src/fake_cert_gen.rs`；
   - 在 `crates/ferry-tls/src/cert_agent.rs` 引入异步 `CertIssuer` Trait、`InProcessIssuer`、有界 LRU+TTL 缓存（替代当前固定 256 条 `DashMap`）与 `Singleflight` 并发合并；
   - 改造 `ferry-egress/src/mitm.rs`，在 `peek_tls_client_hello` 拿到真实 SNI 后异步 `cert_agent.fetch(sni).await`，消除同步 `ResolvesServerCert` 阻塞。
2. **Phase 2 — 独立二进制 `bin/ferry-fcgen` 落地**
   - 新增 `bin/ferry-fcgen`（Workspace 第 4 个二进制），支持 UDS（同机默认）与 mTLS TCP/HTTP2（跨机集群）；
   - 落地独立 CPU Worker Pool、`deny_domains` 双保险校验、结构化签发审计日志与 Prometheus 指标；
   - `ferry-ctl cert` 新增 `ferry-ctl cert test-fcgen --host api.openai.com` 连通性与延迟探测子命令。
3. **Phase 3 — 集群高可用与 KMS / HSM 硬件隔离**
   - `RemoteFcgenIssuer` 支持多端点轮询、熔断与自动摘除；
   - 抽象 `CaSigner` Trait，支持对接 HashiCorp Vault PKI、AWS KMS 与 PKCS#11 HSM，实现企业级 CA 私钥“永不落地”。
