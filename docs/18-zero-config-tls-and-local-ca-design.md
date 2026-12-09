# 18. `crates/ferry-tls` 统一 TLS、本地 PKI、双向 mTLS 与 HTTPS 回源治理架构设计

> **核心目标**：将 TLS 证书签发、解析盘点、入站卸载（含零配置 Local Root CA 与双向 mTLS）及出站 HTTPS 回源从传输层（`ferry-transport`）中彻底解耦，沉淀为独立的底层安全基础设施 Crate **`crates/ferry-tls`**，在**零外部 `openssl` 依赖、零新增第三方 Crate** 的前提下，同时解决“本地/Docker 无证书无法启动 `:8443` HTTPS”、“静态与动态证书缺少统一过期监控”、“微服务零信任双向 mTLS”以及“`ferry-upstream` HTTPS 加密回源”四大核心诉求。

---

## 1. 为什么要独立拆分 `crates/ferry-tls`？

在拆分前，TLS 相关逻辑寄生在 `ferry-transport` 中，存在三个结构性瓶颈：

1. **打破回源 HTTPS 的依赖环**：`ferry-transport`（因 L4 流代理复用上游池）依赖了 `ferry-upstream`，导致 `ferry-upstream` 无法反向引用 `ferry-transport` 来实现 `scheme = "https"` 加密回源与 HTTPS 主动健康检查。将 `ferry-tls` 下沉为仅依赖 `ferry-core` / `ferry-router` / `ferry-config` 的基础层后，**入站 (`ferry-ingress`)** 与 **出站回源 (`ferry-upstream`)** 可无环共享同一套 TLS 引擎。
2. **开箱即用零配置 HTTPS（告别“没证书只能起 HTTP”）**：传统网关必须预先准备 `.crt`/`.key` 才能开启 TLS，而在极简静态容器镜像（`FROM airdb/rustbox`）中又没有 `openssl` 命令。内置纯 Rust PKI 后，任意节点零配置即可启动 `:8443` HTTPS（支持 HTTP/2 `h2` 与 `ferry-fingerprint` `JA3`/`JA4` 指纹嗅探）。
3. **静态与动态证书的统一可观测性**：无论是生产挂载的 PEM 证书还是内置生成的 Root CA / 叶证书，都需要统一解析 X.509 到期时间、剩余天数与 SAN 列表，输出 Prometheus 过期告警指标。

---

## 2. 模块划分与依赖拓扑

```mermaid
flowchart TB
    subgraph Foundation["基础层"]
        CORE["ferry-core"]
        RTR["ferry-router (DomainMatcher)"]
        CFG["ferry-config (Schema)"]
    end

    subgraph TlsCrate["crates/ferry-tls (独立 TLS 与 PKI 引擎)"]
        KG["keygen.rs<br/>纯 Rust ring ECDSA P-256<br/>LocalRootCa & 自签叶证书"]
        INSP["inspect.rs<br/>纯 Rust X.509 DER/PEM 解析<br/>Subject/SAN/到期剩余天数/指纹"]
        ACC["acceptor.rs<br/>SniCertResolver · AutoTlsRuntime<br/>min_version(1.2/1.3) · 入站 mTLS"]
        CONN["connector.rs<br/>UpstreamTlsConnector<br/>系统/自定义 CA · 出站 mTLS"]
    end

    subgraph Consumers["上层消费方"]
        UP["ferry-upstream<br/>scheme = 'https' 加密回源<br/>& HTTPS 主动探活"]
        ING["ferry-ingress<br/>:8443 HTTPS / HTTP2 / WSS<br/>& 客户端证书身份注入"]
        PRX["ferry-proxy (:9090)<br/>/api/tls/status & /api/tls/ca.crt<br/>ferry_tls_cert_* 指标"]
        CTL["ferry-ctl cert<br/>status | export-ca | init | inspect"]
    end

    CORE & RTR & CFG --> TlsCrate
    KG & INSP --> ACC
    INSP --> CONN
    CONN --> UP
    ACC & UP --> ING
    ACC & INSP --> PRX
    KG & INSP --> CTL
```

---

## 3. 四大核心子模块设计

### 3.1 `keygen.rs` — 纯 Rust RFC 5280 X.509v3 本地 PKI 签发器
复用 `rustls` 底层的 `ring`（ECDSA P-256 / `secp256r1` + `ecdsa-with-SHA256`）与确定性安全 Rust ASN.1 DER 编码器（零 `unsafe`）：
- **Local Root CA（10 年期）**：`BasicConstraints(critical, cA=TRUE)`、`KeyUsage(critical, digitalSignature|keyCertSign|cRLSign)`、`SubjectKeyIdentifier`；支持通过 `[tls] storage_dir` 持久化 `ferry-local-ca.crt/.key`（容器重启根证书不变，本机只需信任一次）。
- **服务端叶证书（365 天期 ≤ Apple/Chrome 398 天上限）**：严格遵循 DER `DEFAULT FALSE` 省略规范编码空 `BasicConstraints SEQUENCE {}`，附带 `ExtendedKeyUsage(serverAuth)`、`AuthorityKeyIdentifier` 及同时支持 DNS / 泛域名 / IPv4 / IPv6 的二进制 `SubjectAltName`，同时通过 `rustls-webpki` 与 `OpenSSL` 严格校验。

### 3.2 `inspect.rs` — X.509 证书元数据盘点与到期预警引擎
纯 Rust 解析任意静态 PEM 或内存 DER 证书的 `TBSCertificate`，提取结构化 `CertMetadata`：
- `subject_cn` / `issuer_cn`、`serial_hex`、`not_before_utc` / `not_after_utc`、`days_remaining`、`expired`、`expiring_soon`（剩余 ≤ 14 天自动置位）、`is_ca`、`sans` 与 `fingerprint_sha256`。
- 原生输出 Prometheus 指标：
  - `ferry_tls_cert_expiry_timestamp_seconds{cert,source}`
  - `ferry_tls_cert_days_remaining{cert,source}`
  - `ferry_tls_certs_expiring_soon`
- 支持 `ferry-ctl cert inspect <path>`：在无 `openssl` 的 `airdb/rustbox` 极简容器内直接盘点任意证书文件的 SAN 与剩余有效期。

### 3.3 `acceptor.rs` — 入站 TLS 卸载、按需动态 SNI、协议基线与入站 mTLS
1. **三级证书解析优先级（`SniCertResolver`）**：
   - 显式静态 `[certificates.*]` 精确/泛域名匹配（最高优先级）；
   - 监听器 `default_cert`（当 `ssl_reject_handshake = false` 时）；
   - `AutoTlsRuntime`（当未配置静态证书或显式设置 `auto_tls = true` 时自动激活：预签发全站 SAN 叶证书 `0ns` 命中 + 未知合法域名 `DashMap` **有界 256 条按需 SNI 实时签发**，防随机 SNI 内存耗尽）。
2. **协议安全基线与入站双向认证（Inbound mTLS）**：
   - `tls_min_version = "1.2" | "1.3"`：支持一键强制纯 TLS 1.3 现代加密基线；
   - `client_ca_path` + `client_auth = "none" | "optional" | "require"`：基于 `WebPkiClientVerifier` 校验客户端证书链；握手通过后自动提取客户端证书 `CN` 与 `SHA-256` 指纹注入回源头 `X-Ferry-Client-Cert-Cn` / `X-Ferry-Client-Cert-Sha256`。

### 3.4 `connector.rs` — 出站回源 `UpstreamTlsConnector`（解锁 `scheme = "https"`）
为 `[upstreams.<name>]`（`type = "upstream_pool"`）提供完整 HTTPS / WSS 回源与主动健康检查能力：
- **信任锚自动发现**：优先加载 `tls_ca_path` 自定义根证书；未指定时自动扫描系统信任库（Linux `/etc/ssl/certs/ca-certificates.crt`、macOS `/etc/ssl/cert.pem`、RHEL `/etc/pki/tls/certs/ca-bundle.crt`）；开发测试环境支持 `tls_insecure_skip_verify = true` 连接内网自签后端。
- **SNI 智能推导与出站 mTLS**：按 `tls_sni` → `peer.host_override`（适配多模型 AI 网关切流至 `api.openai.com` 等外部 HTTPS 端点）→ 目标主机名自动推导握手 SNI；支持 `tls_client_cert_path` / `tls_client_key_path` 出站双向认证。
- **HTTPS Keep-Alive 连接池无缝复用**：握手完成后的 `TlsStream<TcpStream>` 直接交由 `HttpKeepAlivePool::handshake_io` 托管，后续请求在已加密长连接上 LIFO 零握手复用。

---

## 4. 声明式配置全景示例

```toml
# 1. 全局零配置 Auto-TLS 与持久化本地 Root CA
[tls]
auto_mode = "local_ca"            # "local_ca" (默认) | "self_signed" | "off"
storage_dir = "/var/log/ferry/tls"
on_demand_sni = true
extra_sans = ["ferry.local"]

# 2. 双栈入站监听器（:8080 HTTP + :8443 零配置 HTTPS / 可选 TLS 1.3 & mTLS）
[ingress.listeners.http_8080]
addr = "0.0.0.0:8080"
tls = false

[ingress.listeners.https_8443]
addr = "0.0.0.0:8443"
protocols = ["http1", "http2"]
tls = true
auto_tls = true
tls_min_version = "1.2"           # "1.2" | "1.3"
# client_ca_path = "/etc/ferry/mtls-client-ca.crt"
# client_auth = "require"         # "none" | "optional" | "require"

# 3. HTTPS 加密回源上游池（支持自定义 CA、SNI 覆盖与出站 mTLS）
[ingress.upstreams.secure_backend]
type = "upstream_pool"
scheme = "https"
tls_sni = "backend.internal"
tls_ca_path = "/etc/ferry/backend-ca.crt"
# tls_client_cert_path = "/etc/ferry/client.crt"
# tls_client_key_path = "/etc/ferry/client.key"
targets = [{ addr = "10.0.1.20:8443", weight = 10 }]

# 4. 单路由同时挂载到 HTTP 与 HTTPS 监听器
[ingress.routes.ping]
listeners = ["http_8080", "https_8443"]
path_exact = "/ping"
priority = 100
upstream = "ping"
```

---

## 5. Admin API 与 `ferry-ctl cert` 四板斧

| 入口 | 用途 |
| :--- | :--- |
| `GET /api/tls/status` | 查看 Auto-TLS 状态、Root CA 指纹、动态 SNI 缓存数，以及全站所有静态/动态证书的 **`certificates[]` 到期剩余天数盘点表** |
| `GET /api/tls/ca.crt` | 直接导出运行中节点（或 Docker 容器）的 Local Root CA PEM 证书 |
| `ferry-ctl cert status` | 终端打印节点 TLS 状态与全部证书剩余有效期表格 |
| `ferry-ctl cert export-ca -o ferry-local-ca.crt` | 一键拉取根证书并打印 `curl --cacert` 与 macOS / Linux 系统信任安装命令 |
| `ferry-ctl cert init --dir ./certs -d api.example.com` | 零 `openssl` 依赖离线签发静态 Root CA + 服务端 PEM 证书对 |
| `ferry-ctl cert inspect ./certs/server.crt` | 零 `openssl` 依赖离线解析任意 PEM/DER 证书的 CN、Issuer、SAN、指纹与剩余天数 |
