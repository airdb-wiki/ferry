# 04. 安全与 WAF 架构设计

Ferry 将安全作为**一等公民**嵌入到从 L3/L4 到 L7 的每一层，综合了 **GoEdge 的抗 CC/权限隔离防火墙**、**Gately 的 OWASP CRS 标准化 WAF 与内置认证网关** 以及 **VEY 的 Keyless TLS 与深度审计**。

---

## 1. 纵深防御分层（Defense in Depth）

```text
L3/L4 核态丢弃  ── ferry-fw (nftables / firewalld / XDP) 毫秒级拉黑高频恶意源 IP
        │
L4 连接防护     ── 单 IP 并发连接数限制、慢速连接超时、SYN/TLS 握手速率限制
        │
L7 快路径拦截   ── 内存 IP 黑白名单 (Radix/Bloom)、GeoIP/ASN 策略、Bot 指纹识别
        │
L7 规则与挑战   ── WAF 规则引擎 (OWASP CRS 语义 + 自定义规则) / CC 频控 / JS Challenge / Captcha
        │
L7 身份访问控制 ── 内置认证网关 (OIDC / Passkey / TOTP / JWT / Forward Auth)
        │
TLS 密钥安全    ── 自动 ACME (RSA+ECDSA 双证书) + 可选 ferry-keyless 私钥卸载
```

---

## 2. 分层 WAF 与防 CC 引擎

### 2.1 两级检测架构（兼顾性能与检出率）
1. **快路径过滤层（微秒级）**：
   - IP / CIDR 黑白名单（支持全局、集群、站点多级继承与临时封禁 TTL）。
   - GeoIP / ASN 地域封锁、Referer 防盗链、User-Agent / 已知扫描器快速匹配。
   - 基于滑动窗口 / 令牌桶的精细化限流（维度可组合：IP、Path、Header、Cookie、认证用户）。
2. **深度规则引擎层（兼容 OWASP CRS 生态）**：
   - 借鉴 Gately 引入 Coraza / OWASP CRS v4 的思路，在架构上将 WAF 规则抽象为 **规则组 → 规则集 → 检查点（Checkpoints）→ 动作（Actions）**。
   - **规则兼容性**：支持直接加载标准 **SecLang / OWASP CRS** 规则集（可通过 Rust 原生规则引擎或独立引擎适配），同时提供对普通用户友好的可视化规则配置（类似 GoEdge 的 Checkpoints 风格：SQLi、XSS、路径穿越、RCE、敏感文件探测）。
   - **响应体与请求体审查**：按 Content-Type 与最大扫描长度（如默认 1MB）流式缓冲检查，避免大文件上传拖垮内存。

### 2.2 防护动作矩阵（借鉴 GoEdge WAF Actions）
命中规则后支持灵活组合动作，而非单一 `403`：
- **`block` / `drop`**：返回自定义拦截页，或直接 RST 断开连接。
- **`challenge_js`**：无感 JS 计算 / Cookie 验证（拦截绝大多数自动化脚本与简单 CC）。
- **`challenge_captcha`**：交互式验证码挑战（图形 / Turnstile / hCaptcha）。
- **`challenge_302` / `307`**：轻量重定向校验。
- **`record_ip`**：自动将源 IP 写入站点/全局黑名单，并可选异步通知 `ferry-fw` 执行系统级 `DROP`（支持自定义封禁 TTL，如 10 分钟）。
- **`log_only`（观察模式）**：仅记录审计日志与告警，不拦截流量，便于新规则灰度上线。

---

## 3. 权限隔离防火墙守护进程：`ferry-fw`（借鉴 GoEdge `firewall-server`）

GoEdge 将防火墙操作从 `EdgeNode` 拆分为独立的 `firewall-server` 是一个极具前瞻性的安全工程实践。Ferry 完整继承并加固这一设计：

- **为什么要独立进程？**
  数据面 `ferry-node` 直接暴露在公网处理不可信输入，应以普通低权限用户运行；操作 Linux `nftables` 需要 `CAP_NET_ADMIN` 特权。将两者分离后，即使数据面出现漏洞，攻击者也无法直接篡改宿主防火墙策略。
- **通信与安全加固**：
  - 默认通过 **Unix Domain Socket**（如 `/run/ferry/fw.sock`，文件权限 `0660` 仅授权 `ferry` 用户组）通信，避免监听 TCP 端口暴露风险；亦支持带 Token 的本地 HTTP 端点。
  - 提供幂等、带原生超时的批量操作接口：
    - `AllowPort(port, proto)` / `RemovePort(port, proto)`
    - `DropSourceIP(ip, ttl_sec)` / `RejectSourceIP(ip, ttl_sec)` / `RemoveSourceIP(ip)`
    - `SyncBlacklist(cidr_list)`（全量/增量同步到 `nftables` Named Set，利用内核 O(1) Hash Set + 自动 timeout 过期，避免规则膨胀）。
- **多后端抽象**：优先 `nftables`（Netlink 直接交互，零子进程 fork 开销），向后兼容 `firewalld` / `iptables` / `mock`（macOS 或非特权容器环境自动降级）。

---

## 4. 内置身份认证网关（借鉴 Gately & Pingap）

面向内部管理后台、自托管应用（NAS/Grafana/Kibana）或零信任入口，Ferry 将认证能力作为标准 Plugin 内置：

- **认证方式**：
  - **Forward Auth**：对接外部认证服务（Authelia、Authentik、自研 SSO）。
  - **内置轻量 IdP（Standalone 友好）**：支持本地用户 + **TOTP 2FA** + **WebAuthn / Passkey** + 外部 **OIDC**（GitHub / Google / Keycloak / 企微飞书）登录，无需额外部署一套认证组件。
  - **API 鉴权**：JWT（JWKS 自动刷新）、API Key、HMAC 签名、Basic Auth、mTLS 客户端证书校验。
- **细粒度授权**：支持按路由路径、HTTP 方法、用户组与来源 CIDR 放行或要求二次认证。

---

## 5. TLS 自动化与 Keyless 私钥卸载（借鉴 VEY + Pingap）

1. **自动化证书生命周期**：
   - 内置 ACME 客户端（支持 Let's Encrypt / ZeroSSL / 自定义私有 CA），同时支持 **HTTP-01**（与数据面无缝协作响应 challenge）与 **DNS-01**（支持通配符证书）。
   - 支持 **RSA + ECDSA 双证书并存**（根据客户端握手套件自动择优），自动更新 OCSP Stapling，避免证书过期事故。
2. **可选 Keyless TLS（`ferry-keyless`）**：
   - 在公有云边缘节点或不可信机房部署 CDN 时，边缘节点**不落盘任何私钥**。
   - 仅保留证书链公钥；当 TLS 握手需要私钥签名（ServerKeyExchange / CertificateVerify）时，边缘节点通过 mTLS 加密通道将摘要发送至中心机房的 `ferry-keyless` 完成签名，兼顾边缘加速性能与核心资产合规。
