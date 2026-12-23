# 22. Ingress 远端私钥签名卸载（`ferry-keyless` / Keyless SSL）架构设计

> **核心目标**：面向边缘 CDN、第三方不可信 POP 节点、多租户 SaaS 边缘接入及金融合规（“TLS 私钥不出核心机房/HSM”）场景，设计独立的 Ingress 远端私钥签名服务 **`ferry-keyless`**（`bin/ferry-keyless`）。边缘 `ferry` 节点仅持有公开证书链（`.crt`）而**零私钥落地**，完整 TLS 握手时仅将待签名摘要经 mTLS 发往 `ferry-keyless` 获取签名结果；同时针对 Ferry 底层 **`rustls` 同步 `Signer` 接口**提出可落地的工程破局方案，并配合集群共享 Session Ticket 将 80%~90% 复连留在边缘本地消化。

> [!IMPORTANT]
> **当前落地状态（截至 `v0.2.0-alpha.2`）**：
> - **已落地可用**：独立 `bin/ferry-keyless`、边缘侧 `KeylessSigningKey` 与常驻连接池、TLS 1.3 上下文校验、客户端 CN 白名单、签名算法白名单、签名审计日志，以及 `ferry-ctl cert test-keyless`。实际可用字段以 [Ingress 配置参考](reference/ingress-config.md) 为准。
> - **尚未落地**：集群共享 Session Ticket（STEK）、HSM / KMS / Vault 后端、`max_signs_per_sec` 限流、Pre-TLS 来源准入（见 [RFC 23](23-deployment-topology-and-traffic-scheduling-design.md)）。在 STEK 落地前，不应按“80%~90% 复连留在边缘”估算签名容量。
> - **可观测性差异**：边缘侧可从 `:9090/metrics` 抓取 `ferry_ingress_keyless_sign_total{result}` 与 `ferry_ingress_keyless_pool_reused_total`，尚无 `key_id` 标签与延迟直方图；签名失败写入 `WARN` 日志与 `ferry_trace_reason_total`，但不进入黑匣子。
> - **安全提醒**：① 监听 TCP 时强制 mTLS，仅回环地址可用 `allow_insecure_tcp = true` 开启明文调试；② `allowed_clients` 为空会拒绝启动，放行所有客户端需显式写 `["*"]`，UDS 客户端标识为 `uds-local`；③ 边缘侧使用 TLS 端点时必须配置 `ca_cert_path`。`v0.2.0-alpha.2` 及更早版本**没有**这三项强制，请自行确认配置齐全。

---

## 1. 背景与适用边界：什么时候需要 `ferry-keyless`？

在 [RFC 18](18-zero-config-tls-and-local-ca-design.md) 中，Ferry 已具备完整的静态证书卸载、零配置 Local Root CA 与双向 mTLS 能力。然而当 Ferry 作为边缘网关/CDN 部署在以下场景时，传统“在每个边缘节点挂载 `.key` 私钥”的模式不再适用：

1. **不可信边缘 / 第三方云商 POP**：边缘节点分布在全球各地或第三方机房，物理与运维边界不可完全信任，一旦单点边缘失陷，磁盘或内存中的业务主站 TLS 私钥将直接泄露。
2. **金融与政企合规红线**：安全审计明确要求生产域名私钥必须留在企业核心区、专有 KMS 或硬件加密机（HSM）内，严禁复制到边缘网络。
3. **多租户 SaaS 托管加速**：客户希望接入 Ferry 边缘加速与 WAF 防护，但不愿向平台交出主域名私钥，只愿在自有内网部署轻量的 `ferry-keyless` 签名代理。

> [!IMPORTANT]
> **不适用场景（避免过度设计）**：若 Ferry 仅部署在自有可信内网或单机环境做常规反向代理，**不应开启 Keyless SSL**——本地静态证书（或通过 KMS/Secret 安全注入内存）在延迟、可用性与运维复杂度上均远优于 Keyless（后者会在每次完整 TLS 握手时引入额外 1 次网络 RTT）。

---

## 2. 双域对称设计：`ferry-keyless` vs `ferry-fcgen`

`ferry-keyless`（Ingress）与 [RFC 21](21-fake-cert-generator-and-ca-isolation-design.md) 的 `ferry-fcgen`（Egress）共同构成 Ferry 的**双域私钥隔离体系**。两者虽共享底层密码学与 mTLS 通信抽象，但**运行进程与密钥边界必须严格隔离**：

| 维度 | `ferry-keyless`（Ingress 入站域） | `ferry-fcgen`（Egress 出站域） |
| :--- | :--- | :--- |
| **核心用途** | 边缘 POP 卸载**自有/客户生产站点**的真实 HTTPS，私钥永不出核心区 | Selective MITM 动态签发**外部目标域名**的伪证书 |
| **隔离的私钥** | 生产业务域名的真实叶证书私钥 | 内部 MITM 中间 CA 私钥 |
| **私钥流向** | **私钥绝对不离开 `ferry-keyless`**；边缘节点只拿到几十字节签名结果 | CA 私钥不离开；签出的**临时叶证书私钥返回给 `ferry`** 缓存复用 |
| **调用模型与延迟** | **高频、强延迟敏感**（每次非复用的完整 TLS 握手都需远端签名） | **低频、重计算**（按域名 LRU 缓存命中率 99%+，仅新域名触发） |
| **典型部署位置** | 企业核心机房、HSM/KMS 边界，甚至**客户自有内网机房** | 出站代理同机（UDS）或企业内网签发集群 |

---

## 3. 整体架构与 Keyless TLS 握手时序

### 3.1 系统拓扑

```mermaid
flowchart TB
    subgraph EdgePOP["边缘 POP 节点：bin/ferry (零私钥落地 · 仅持公开 .crt)"]
        ACC["ferry-tls / SniCertResolver<br/>匹配 keyless = true 证书"]
        TICKET["集群共享 Session Ticket (STEK)<br/>80%~90% 复连在边缘本地 0/1-RTT 完成"]
        KSK["KeylessSigningKey<br/>(实现 rustls::sign::SigningKey)<br/>完整握手时触发远端签名"]
        POOL["有界阻塞握手隔离池 (spawn_blocking)<br/>+ mTLS 长连接多路复用客户端"]
    end

    subgraph CoreZone["核心区 / 客户内网：bin/ferry-keyless (私钥安全边界)"]
        FE["mTLS 接入层 (强制双向认证)<br/>校验边缘节点客户端证书 & key_id 授权"]
        GUARD["防签名预言机护栏 (Anti-Oracle)<br/>仅放行合法 TLS 1.3 CertificateVerify /<br/>受控 TLS 1.2 SKE 签名 · 禁用 RSA 解密降级"]
        PROV["KeyProvider 签名引擎<br/>本地受限密钥 / PKCS#11 HSM / KMS / Vault"]
        AUD["结构化签名审计日志 & Prometheus 指标"]
    end

    ACC -->|"复连命中 Ticket"| TICKET
    ACC -->|"首次完整握手"| KSK --> POOL
    POOL -->|"mTLS 长连接 (仅发握手摘要)"| FE
    FE --> GUARD --> PROV
    GUARD --> AUD
```

### 3.2 TLS 1.3 完整握手 vs 复连时序

```mermaid
sequenceDiagram
    participant C as 外部客户端
    participant E as 边缘 bin/ferry (仅持 .crt)
    participant K as 核心区 bin/ferry-keyless (持 .key)

    rect rgb(235, 245, 255)
        Note over C,K: 场景 A：首次完整 TLS 1.3 握手（触发 1 次远端签名）
        C->>E: ClientHello (SNI = api.bank.com)
        E->>E: 边缘本地完成 ECDHE 密钥交换，计算 Transcript Hash
        E->>K: SignRequest { key_id, scheme: ECDSA_P256_SHA256, message } (mTLS)
        K->>K: 校验边缘节点授权 + TLS 1.3 上下文前缀检查 + 私钥签名
        K-->>E: SignResponse { signature (64B~256B) }
        E-->>C: ServerHello + Certificate (.crt) + CertificateVerify (远端签名) + Finished + NewSessionTicket
        C-->>E: Finished（握手完成，后续对称加密数据全在边缘本地处理）
    end

    rect rgb(238, 252, 240)
        Note over C,E: 场景 B：后续复连（Session Resumption，完全不经过 ferry-keyless）
        C->>E: ClientHello + Pre-Shared Key (Session Ticket)
        E->>E: 边缘本地用集群共享 STEK 解密 Ticket 完成校验
        E-->>C: ServerHello + Finished（0 次远端签名，无额外 RTT）
    end
```

---

## 4. `rustls` 架构下的核心工程挑战与破局方案

Ferry 采用纯 Rust `rustls 0.23`（`ring`），而非 OpenSSL/BoringSSL。在落地 Keyless SSL 时，必须正面解决一个关键的底层约束：

- **问题本质**：OpenSSL（`ASYNC_pause_job`）与 BoringSSL（`SSL_PRIVATE_KEY_METHOD` 返回 `ssl_private_key_retry`）支持在 TLS 握手中间挂起状态机等待远端网络签名；而 **`rustls 0.23` 的 `rustls::sign::Signer::sign(&self, message: &[u8]) -> Result<Vec<u8>, Error>` 是同步接口**，无法直接在方法内 `.await` 远端 RPC。
- **直接阻塞的后果**：若在 Tokio 异步工作线程内直接 `block_on` 等待跨机房签名（5~50ms），几百个并发新握手就会彻底打满并饿死整个数据面的 Tokio I/O 线程。

### 三层工程破局方案

1. **有界阻塞握手隔离池（隔离同步等待）**：
   - 仅当 `ClientHello` SNI 命中的证书配置了 `keyless = true`（且未命中 Session Resumption）时，边缘节点才将本次 `TlsAcceptor` 的初始完整握手阶段切入独立的**有界阻塞线程池**（例如 `max_concurrent_handshakes = 512`），在 `Signer::sign` 内通过有界通道向 Tokio 后台维护的 mTLS 长连接池提交签名请求并带超时阻塞等待；
   - **握手一旦完成**，立即将 `TlsStream` 交回正常 Tokio 异步 I/O 线程进行 HTTP/2 与业务转发——长连接生命周期内**零阻塞线程占用**；
   - 当并发完整握手超过 `max_concurrent_handshakes` 时快速拒绝（`ING_TLS_KEYLESS_OVERLOADED`），保护普通非 Keyless 业务与存量连接不受影响。
2. **集群共享 Session Ticket（把 80%~90% 流量留在边缘本地）**：
   - 为所有边缘 POP 配置统一轮换的 **Session Ticket Encryption Key（STEK，建议每 1~4 小时通过控制面安全轮换，保留最近 2 个历史 Key 用于解密）**；
   - 绝大多数浏览器/移动端复连直接在边缘本地完成 TLS 1.3 PSK / TLS 1.2 Ticket 恢复，彻底绕过 `ferry-keyless`，将远端签名 QPS 压低一个数量级。
3. **mTLS 长连接多路复用 + 长期异步演进**：
   - 边缘节点与 `ferry-keyless` 之间维护常驻 mTLS HTTP/2（或定长帧多路复用 TCP）连接池，避免每次签名产生 TCP/TLS 建连开销；
   - 长期跟踪 `rustls` 上游异步 `Signer`（Async Private Key）特性，待稳定后可无缝移除 `spawn_blocking` 适配层，实现纯异步零线程等待。

---

## 5. 核心安全护栏：防止沦为「签名预言机（Signing Oracle）」

Keyless 服务最大的安全风险，是攻击者劫持某台边缘节点后，将 `ferry-keyless` 当作“万能签名机”去伪造任意数据或降级攻击。`ferry-keyless` 必须强制内置四道硬性护栏：

1. **强制 mTLS + `key_id` 细粒度 ACL**：
   - 禁止明文监听；边缘节点必须携带受信任的客户端证书，提取客户端证书 `CN` / `SAN` / 指纹后，校验该节点是否有权调用请求的 `key_id`（防止 A 区域或 B 租户的边缘节点调用核心主站私钥）。
2. **严格协议上下文校验（Anti-Oracle）**：
   - **TLS 1.3**：强制校验待签名 `message` 必须以 RFC 8446 规定的 64 字节 `0x20` + `"TLS 1.3, server CertificateVerify\0"` 为前缀，拒绝签名任意业务报文或伪造证书（无法被用来冒充 CA 签证书）。
   - **禁用 RSA 静态密钥交换解密（`RSA_PKCS1` Decrypt）**：仅允许前向安全密码套件（ECDHE），从根源彻底免疫 Bleichenbacher 填充预言机攻击。
   - **禁用弱签名算法**：默认仅放行 `ECDSA_NISTP256_SHA256`、`ECDSA_NISTP384_SHA384`、`ED25519`、`RSA_PSS_SHA256/384`，拒绝 SHA-1。
3. **私钥后端抽象（`KeyProvider` Trait）**：
   - 支持本地受控文件（`0400` 权限）、**PKCS#11 HSM**、**AWS KMS / GCP Cloud KMS / HashiCorp Vault Transit**，满足最高等级“私钥永不以明文形式进入操作系统内存”的合规要求。
4. **独立速率限制与不可篡改审计**：
   - 按 `client_cn` 与 `key_id` 维度实施签名限流与异常突发告警；每笔签名记录结构化日志（`client_cn`、`key_id`、`scheme`、`tls_version`、`latency_us`、`result`）。

---

## 6. 声明式配置 Schema 设计

### 6.1 边缘 `ferry.toml`（Ingress 侧）

```toml
# 1. 定义 Keyless 远端签名集群（仅在有证书引用 keyless = true 时激活）
[ingress.keyless]
endpoints = ["https://keyless-1.corp.internal:9445", "https://keyless-2.corp.internal:9445"]
client_cert_path = "/etc/ferry/keyless-client.crt"
client_key_path  = "/etc/ferry/keyless-client.key"
ca_cert_path     = "/etc/ferry/keyless-ca.crt"
timeout_ms = 300                       # 单次远端签名超时
max_concurrent_handshakes = 512        # 边缘有界阻塞握手隔离池上限

# 2. 证书声明：仅提供公开证书链 cert_path，不提供 key_path
[certificates.bank_prod]
domains = ["api.bank.com", "*.bank.com"]
cert_path = "/etc/ferry/certs/bank-fullchain.crt"
keyless = true
key_id = "bank-prod-ecdsa-2026"
```

### 6.2 核心区 `ferry-keyless.toml`（独立签名服务）

```toml
[server]
listen = "0.0.0.0:9445"
# 强制 mTLS：仅允许持有受信任边缘客户端证书的节点接入
tls_cert_path = "/etc/ferry-keyless/server.crt"
tls_key_path  = "/etc/ferry-keyless/server.key"
client_ca_path = "/etc/ferry-keyless/edge-clients-ca.crt"
metrics_addr = "127.0.0.1:9446"

[security]
require_tls13_context_prefix = true    # 强制校验 TLS 1.3 CertificateVerify 上下文（TLS 1.2 握手会被拒签）
allowed_schemes = [
  "ecdsa_nistp256_sha256",
  "ecdsa_nistp384_sha384",
  "rsa_pss_sha256",
]

[keys.bank-prod-ecdsa-2026]
key_path = "file:///etc/ferry-keyless/keys/bank-prod.key"
allowed_clients = ["edge-pop-hk-*", "edge-pop-sg-*"]
# 规划中（尚未实现，启用会被预检拒绝）：backend = "pkcs11" | "kms"、max_signs_per_sec
```

---

## 7. 部署边界与 Pre-Keyless 来源准入联动

在 Ingress 边缘卸载与 `ferry-keyless` 联合部署时，必须严格遵守 **「先来源准入，后 Keyless 签名」** 原则，防止未授权来源触发远端签名打爆核心区签名池与 HSM（Keyless 放大攻击）：

1. **Pre-TLS / Pre-Keyless 前置拦截**：在发起远端 Keyless 签名之前，先在 L4 与 `ClientHello` 嗅探阶段完成**来源地址（IP）、来源网段（CIDR/ASN）、来源国家（GeoIP）与合法 SNI 域名**拦截，未通过直接拒绝握手（0 次 Keyless 调用）。
2. **合规域就近签名与管理面隔离**：边缘 POP 就近连接同合规域的 `ferry-keyless` 集群，`ferry-keyless` 仅监听内网/专线管理网段，不暴露公网。

> 完整的 Ingress 五维来源限制（来源地址 / 来源域名 / 来源网段 / 来源 ASN / 来源国家）分层拦截架构、配置示例与全局部署分区拓扑，详见独立设计文档 **[RFC 23：部署拓扑、Ingress 多维来源准入与 Egress 四类出口 IP 调度设计](23-deployment-topology-and-traffic-scheduling-design.md)**。

---

## 8. 可观测性、原因码与排障对照

### 8.1 核心 Prometheus 指标

- **边缘侧（`ferry`）**：
  - `ferry_ingress_keyless_sign_total{key_id,result="ok|timeout|denied|overloaded|error"}`
  - `ferry_ingress_keyless_sign_duration_seconds{key_id}`（监控跨机房签名 RTT）
  - `ferry_ingress_keyless_inflight_handshakes`（当前占用阻塞握手池的并发数）
  - `ferry_ingress_tls_resumption_total{resumed="true|false"}`（核验 Session Ticket 复用率是否达标）
  - `ferry_ingress_pre_tls_blocked_total{reason="ip|cidr|country|unknown_sni"}`（验证 Pre-Keyless 来源拦截是否有效挡住无效握手）
- **签名侧（`ferry-keyless`）**：
  - `ferry_keyless_sign_requests_total{client_cn,key_id,scheme,result}`
  - `ferry_keyless_backend_duration_seconds{backend}`（区分网络延迟与 HSM/KMS 硬件签名耗时）

### 8.2 故障排查矩阵

| 异常标识 / `reason_code` | 典型表现 | 常见根因与处置 |
| :--- | :--- | :--- |
| `ING_TLS_KEYLESS_UNREACHABLE` | 客户端 TLS 握手直接重置/断开 | 边缘到核心区专线中断、mTLS 客户端证书过期或 `ferry-keyless` 不可达；检查双活端点健康状态 |
| `ING_TLS_KEYLESS_TIMEOUT` | 完整握手耗时飙升至 `timeout_ms` 后失败 | 跨机房 RTT 抖动或后端 HSM/KMS 签名排队；对比 `ferry_ingress_keyless_sign_duration_seconds` 与 `ferry_keyless_backend_duration_seconds` 定责 |
| `ING_TLS_KEYLESS_DENIED` | 边缘节点签名被核心区拒绝 | `key_id` 未登记、`client_cn` 不在 `allowed_clients` 白名单、客户端协商了被禁用的算法，或使用 TLS 1.2 握手 |
| `ING_TLS_KEYLESS_ERROR` | 核心区签名执行失败 | 私钥与证书不匹配或签名线程异常，查看 `ferry-keyless` 日志 |
| `ING_TLS_KEYLESS_OVERLOADED` | 高并发新连接握手被边缘快速拒绝 | 突发握手洪峰打满 `max_concurrent_handshakes`、Session Ticket 复用率骤降（检查集群 STEK 同步），或 Pre-TLS 来源拦截未生效导致扫描流量击穿到 Keyless 层 |

---

## 9. 分阶段实施路线图

1. **Phase 1 — `crates/ferry-tls` 签名抽象与 Session Ticket 增强**
   - 在 `crates/ferry-tls` 中实现 `KeylessSigningKey`（适配 `rustls::sign::SigningKey`）、有界阻塞握手隔离池与集群共享 STEK 轮换机制；
   - 补齐 `ING_TLS_KEYLESS_*` 状态码与 Prometheus 指标。
2. **Phase 2 — 独立二进制 `bin/ferry-keyless` 落地**
   - 新增 `bin/ferry-keyless`（与 `ferry`、`ferry-ctl`、`ferry-fw`、`ferry-fcgen` 并列），实现强制 mTLS 接入、Anti-Oracle 上下文校验、`allowed_clients` ACL、本地密钥后端与 `ferry-ctl cert test-keyless` 探活命令。
3. **Phase 3 — 硬件级 HSM/KMS 与纯异步握手演进**
   - 接入 PKCS#11 HSM 与云 KMS/Vault Transit 后端；
   - 随 `rustls` 上游异步 `Signer` 成熟后，将阻塞握手池平滑升级为纯异步无线程等待实现。
