# 23. 部署拓扑、Ingress 多维来源准入与 Egress 四类出口 IP 调度设计

> **核心目标**：系统化定义 Ferry 在生产环境中的**网络分区部署拓扑**与**双域流量调度规范**——在 **Ingress 入站域** 建立覆盖**来源地址、来源域名、来源网段、来源 ASN、来源国家**的五维分层准入体系（并与 `ferry-keyless` / WAF / GSLB 联动）；在 **Egress 出站域** 建立覆盖**固定出口 IP、固定出口网段、动态出口 IP、匿名出口 IP**的四类出口池调度与 ASN 属性治理机制（并与 `ferry-fcgen` / Anti-SSRF / MTU 治理协同）。

> [!WARNING]
> **当前落地状态（截至 `v0.2.0-alpha.2`）：本文为设计规范，第 4 节的准入与出口池字段均尚未实现。** 写入 `pre_tls_acl`、`access_policy`、`pool_tier` 等字段会被预检以 `unknown field` 拒绝；`v0.2.0-alpha.2` 及更早版本则会静默忽略，**预检通过但不产生任何拦截效果**，切勿据此认为防护已生效。
>
> 现阶段可用的替代能力：
> - **Ingress**：`ip_acl` 插件（HTTP 层）、路由的 `countries` / `exclude_countries` / `regions`、Condition DSL `geo.asn`（数据来自 `[geo]` 静态 CIDR 表，不支持 MMDB）、`ssl_reject_handshake` 与 `fingerprint` 插件的 `block_domain_fronting`；
> - **Egress**：每个出口单独定义 `direct`（`bind_ip`）、`interface` 或 `proxy_chain`（单个 `proxy_addr`），由出站策略选择。
>
> 字段说明见 [Ingress 配置参考](reference/ingress-config.md) 与 [Egress 配置参考](reference/egress-config.md)。

---

## 1. 生产级网络分区部署拓扑

在多节点、跨区域生产部署中，必须严格区分**不可信边缘区**、**受控内网代理区**、**核心私钥安全域**与**外部出口 IP 池**，确保敏感资产（`ferry-keyless` 业务私钥、`ferry-fcgen` MITM CA 私钥）永不外漂到边缘或不可信出口节点：

```mermaid
flowchart TB
    subgraph InternetIn["公网入站流量 (多国家 / 多网段 / 多域名)"]
        CLI["外部客户端 / 浏览器 / 合作伙伴"]
    end

    subgraph EdgeZone["边缘接入区 (Edge POP · 零私钥落地)"]
        ING["bin/ferry (Ingress)<br/>1. L4 Pre-TLS: 来源 IP / CIDR / ASN / 国家拦截<br/>2. ClientHello: SNI 域名与租户准入<br/>3. L7: Host / Origin / Referer & WAF"]
    end

    subgraph CoreZone["核心安全域 (受控内网 / VPC / HSM 边界)"]
        KEYLESS["bin/ferry-keyless<br/>(Ingress 业务生产私钥 · 强制 mTLS)"]
        FCGEN["bin/ferry-fcgen<br/>(Egress MITM 中间 CA · UDS / mTLS)"]
        EGR["bin/ferry (Egress 第一跳可信代理)<br/>策略裁决 · Anti-SSRF · Selective MITM DLP<br/>出口池标签调度器 (ferry-escaper)"]
    end

    subgraph EgressPools["四类 Egress 出口 IP 池 (标签隔离 · 禁止跨级越权 Fallback)"]
        P1["① 固定出口 IP<br/>专用白名单 API / 金融接口"]
        P2["② 固定出口网段 (/29~/24)<br/>大规模白名单 / 租户哈希选 IP"]
        P3["③ 动态出口 IP<br/>弹性 NAT / 拨测 / 轮换采集"]
        P4["④ 匿名出口 IP<br/>多跳 ProxyChain / 隐私中继"]
    end

    CLI --> ING
    ING -.->|"仅通过 Pre-TLS 准入的完整握手<br/>专线 mTLS 远端签名"| KEYLESS
    EGR -.->|"命中 mitm_domains<br/>UDS / 内网 mTLS 拉证"| FCGEN
    EGR --> P1 & P2 & P3 & P4
```

---

## 2. Ingress 部署与多维来源准入调度

Ingress 侧面向公网不可信流量，调度与防护的核心原则是 **「越早拦截成本越低」**——将 **来源地址（IP）、来源域名、来源网段（CIDR）、来源 ASN（自治系统号）、来源国家（GeoIP）** 五个维度下沉到三道分层防线中，避免非法流量进入高开销的 TLS 卸载（尤其是 [RFC 22 `ferry-keyless`](22-keyless-ssl-and-ingress-key-isolation-design.md) 远端签名）与后端业务池。

### 2.1 五维来源限制的分层拦截矩阵

| 拦截层级 | 生效时机 | 核心限制维度 | 典型动作与调度价值 |
| :--- | :--- | :--- | :--- |
| **L4 / Pre-TLS 层** | TCP `accept` 后、TLS 握手前（**0 次 TLS/Keyless 开销**） | **来源地址（Source IP）**、**来源网段（CIDR）**、**来源 ASN（本地 GeoIP-ASN / MMDB）**、**来源国家（GeoIP）** | 基于客户端真实 IP（或经可信 `PROXY Protocol v2` 还原的真实源 IP）直接执行黑白名单拦截；按 **ASN** 一步拦截公有云扫描器/高危机房自治系统（无需手工维护数百条零散 CIDR），或封禁禁入国家，彻底阻断对 Keyless 签名池的放大攻击 |
| **Pre-Keyless / SNI 层** | `PrefixedStream` 嗅探 `ClientHello` 后、触发私钥签名前 | **请求域名（SNI）** + **按域名绑定的来源网段 / ASN / 国家策略** | 校验 SNI 是否属于合法托管域名（未知 SNI 直接 `ssl_reject_handshake`）；对管理后台、金融接口等高敏域名，在握手前即校验来源网段、合作方/运营商 ASN 与来源国家，不满足直接断连 |
| **L7 / HTTP 层** | TLS 握手完成后、路由回源前 | **来源域名（`Host` / `Origin` / `Referer`）** + **SNI/`Host` 一致性校验** + 细粒度 Geo / ASN / CIDR 分流 | 防御域前置（Domain Fronting，禁止用合法 SNI 请求未授权 `Host`）；通过 `Origin`/`Referer` 限制合法来源域名防跨站滥用与防盗链；按**来源 ASN（运营商识别，如电信/联通/移动/海外 ISP）**与国家将流量调度至同运营商最优上游集群（SubCluster） |

### 2.2 Ingress 地域亲和与合规部署要点

1. **真实源 IP 还原边界**：仅信任来自前置四层负载均衡（NLB/SLB/Anycast）可信网段的 `PROXY Protocol` 或 `X-Forwarded-For`，严禁直接采信公网客户端伪造的 `X-Forwarded-For` 作为来源 IP/网段/国家判定依据。
2. **合规域分区与就近签名**：GSLB 将不同国家/地区的来源流量调度至对应边缘 POP 后，边缘 POP 应就近连接同合规域内的 `ferry-keyless` 集群与上游源站，避免跨境私钥调用合规风险并控制握手 RTT。
3. **动态更新与零中断**：来源 IP/网段黑名单与 GeoIP 数据库支持热加载（`SIGHUP` / 控制面推送），不中断已有长连接。

---

## 3. Egress 部署与四类出口 IP 调度治理

在 Egress 出站域，不同业务对**源 IP 稳定性、白名单合规、并发容量、反封禁与隐私匿名性**的诉求截然相反。Ferry 调度器（`ferry-escaper`）必须将出口资源明确划分为 **四类出口 IP 池**，并实施严格隔离与差异化调度：

### 3.1 四类出口 IP 治理与调度矩阵

| 出口 IP 类型 | 典型业务场景 | 调度与选路策略 | 核心工程风险与治理措施 |
| :--- | :--- | :--- | :--- |
| **① 固定出口 IP**<br/>（Static Dedicated IP） | 金融/政务/合作方 API（强单 IP 白名单）、企业固定审计出口 | `Direct` Escaper 绑定单一专用公网 IP（`bind_ip`）或专属固定 NAT 网关 | **1) 严防信誉污染**：按租户/业务独享固定 IP，严禁爬虫或低信誉流量混用；<br/>**2) 防源端口耗尽**：单 IP 对同一目标 `IP:443` 存在约 6 万五元组上限，必须启用上游 Keep-Alive 复用并在高并发时升级至固定网段 |
| **② 固定出口网段**<br/>（Static Egress CIDR） | 大规模白名单出口（`/29`、`/28`、`/24`）、高并发 SaaS/AI API 集群 | 在固定公网段内支持 **租户/目标域名一致性哈希**（保会话粘性）或 **健康度加权轮询** 动态选 `bind_ip` | 既满足对端按 CIDR 加白，又化解单 IP 源端口瓶颈与上游单 IP 频控；调度器需持续探测网段内各 IP 的丢包、延迟与封禁（403/429）比例，**自动摘除异常（脏）IP** 并在恢复后半开探测回归 |
| **③ 动态出口 IP**<br/>（Dynamic / Rotating IP） | 弹性 NAT 池、多地区拨测、合规数据采集、反单点封禁 | 对接云弹性 NAT 池或上游轮换代理池（`ProxyChain`），支持按请求/按会话/按时间窗切换出口 IP | **1) CDN 漂移与大证书**：不同出口 IP 会被 GSLB 调度到不同边缘节点（可能遇到大体积 SAN 证书，见 [TLS 大体积证书排查](runbook-tls-large-certificate.md)）；<br/>**2) 低 MTU 黑洞**：动态隧道（PPPoE/GRE/WireGuard）MTU 常 < 1500B，需配置 MSS Clamping 防 TLS 握手大包丢弃；<br/>**3) 容忍会话失效**：IP 变更会导致上游 TLS Session Resumption 失效，需合理评估首包延迟 |
| **④ 匿名出口 IP**<br/>（Anonymous / Privacy IP） | 威胁情报探测、安全研究、高隐私去关联化出网 | 经多跳 `ProxyChain`、隐私中继网络或隔离的第三方匿名出口池出网 | **1) 防中间节点劫持**：上游 `UpstreamTlsConnector` 必须强制严格校验证书链（严禁 `tls_insecure_skip_verify`）；<br/>**2) 防 DNS 与拓扑泄漏**：强制远端解析或 DoH/DoT，严格清洗 `X-Forwarded-For`/`Via`/`Forwarded` 等请求头并叠加 Anti-SSRF；<br/>**3) 强延迟容忍**：多跳 RTT 叠加，需独立配置更宽松的建连与握手超时 |

### 3.2 Egress 调度与 `ferry-fcgen` 的三条硬性红线

1. **严禁跨级越权 Fallback（防身份暴露与白名单污染）**：
   - **匿名出口池**与**动态出口池**发生故障时，**绝对禁止**自动回落（Fallback）到企业的**固定出口 IP / 固定出口网段**，防止高敏探测流量暴露企业真实出口身份或连坐污染白名单 IP。
2. **MITM 与 `ferry-fcgen` 严禁随动态/匿名出口外漂**：
   - 当流量走动态或匿名出口（尤其是第三方 `ProxyChain`）时，Selective MITM 解密、Prompt DLP 与 [RFC 21 `ferry-fcgen`](21-fake-cert-generator-and-ca-isolation-design.md) 证书签发必须在**可信内网的第一跳 `ferry` 代理**完成，再由 `ferry-escaper` 转发至外部出口池；绝不允许把 CA 私钥部署到不可信的外部出口节点。
3. **脏 IP 自动隔离与出口 ASN 属性调度**：
   - 对固定网段与动态池中的每个出口 IP 独立维护健康分（连接超时率、TLS 握手失败率、上游 403/429/验证码比例），异常 IP 自动降权或移入冷却隔离队列；
   - 为出口池显式标注 **出口 ASN 编号与 ASN 类型（`datacenter` 机房 / `isp` 住宅宽带 / `mobile` 移动蜂窝）**：面对按来源 ASN 类型做风控的目标站点（如拦截纯 IDC 机房 ASN），调度器可按业务策略精准路由至匹配的 ISP/住宅 ASN 出口池，并结合目标 IP 的 ASN 做同网就近选路。

---

## 4. 声明式配置全景示例（设计草案，当前版本不可用）

### 4.1 Ingress 五维来源准入配置

```toml
# 1. Listener 级 Pre-TLS 准入（在 TLS 握手与 Keyless 签名前直接生效）
[ingress.listeners.https_edge.pre_tls_acl]
trust_proxy_protocol_cidrs = ["10.0.0.0/8"]    # 仅信任内网 LB 传入的真实源 IP
geoip_country_db = "/etc/ferry/GeoLite2-Country.mmdb"
geoip_asn_db = "/etc/ferry/GeoLite2-ASN.mmdb"  # 本地 ASN 库零网络查表
deny_ips = ["203.0.113.45"]
deny_cidrs = ["198.51.100.0/24", "192.0.2.0/24"]
deny_asns = [14061, 20473]                     # 拦截高危云主机/扫描器自治系统
allow_countries = ["CN", "SG", "HK", "JP"]
ssl_reject_unknown_sni = true                  # 未知 SNI 直接拒绝握手

# 2. 租户/域名级精细来源控制（SNI + 来源网段/ASN/国家 + L7 Origin/Referer 来源域名）
[ingress.tenants.bank_admin.access_policy]
sni_domains = ["admin.bank.com"]
allow_source_cidrs = ["10.20.0.0/16", "198.18.0.0/15"]
allow_source_asns = [4134, 4837, 58453]        # 限定仅允许指定运营商或合作方 ASN 接入
allow_source_countries = ["CN", "SG"]
allow_origin_domains = ["https://portal.bank.com", "https://admin.bank.com"]
enforce_sni_host_match = true                  # 防域前置（Domain Fronting）
```

### 4.2 Egress 四类出口 IP 池与调度策略配置

```toml
# ① 固定出口 IP（金融/强白名单合作方专用）
[egress.escapers.partner_static_ip]
type = "direct"
pool_tier = "static_ip"
asn = 45102
asn_type = "datacenter"                        # "datacenter" | "isp" | "mobile"
bind_ip = "203.0.113.10"

# ② 固定出口网段（高并发白名单出口，按目标域名一致性哈希 + 脏 IP 自动摘除）
[egress.escapers.prod_static_cidr]
type = "direct"
pool_tier = "static_cidr"
asn = 45102
asn_type = "datacenter"
bind_cidrs = ["203.0.113.128/28"]
selection_policy = "consistent_hash_dst_host"  # 或 "weighted_round_robin"
eject_on_429_rate = 0.25

# ③ 动态出口 IP（轮换 NAT / 拨测采集池，支持按 ISP/住宅 ASN 调度与 MSS Clamping）
[egress.escapers.rotating_dynamic_pool]
type = "proxy_chain"
pool_tier = "dynamic_ip"
asn_type = "isp"
peers = ["http://dyn-gw-1.internal:3128", "http://dyn-gw-2.internal:3128"]
fallback_allowed = false

# ④ 匿名出口 IP（多跳隐私出口，强制严格验签、清洗追踪头、严禁回落固定 IP）
[egress.escapers.privacy_anonymous_pool]
type = "proxy_chain"
pool_tier = "anonymous"
peers = ["socks5h://anon-hop-1.internal:1080"]
strip_forwarding_headers = true
remote_dns_only = true
fallback_allowed = false                       # 红线：严禁回落到企业固定出口 IP
```

---

## 5. 可观测性与调度排障要点

### 5.1 核心 Prometheus 指标（规划中）

- **Ingress 来源准入**：
  - `ferry_ingress_pre_tls_blocked_total{reason="ip|cidr|asn|country|unknown_sni"}`
  - `ferry_ingress_l7_source_blocked_total{reason="origin|referer|domain_fronting|asn|country|cidr"}`
- **Egress 出口池调度**：
  - `ferry_egress_pool_requests_total{pool_tier="static_ip|static_cidr|dynamic_ip|anonymous",asn_type,escaper,result}`
  - `ferry_egress_pool_active_ips{escaper}` / `ferry_egress_pool_ejected_ips{escaper}`（监控固定网段与动态池中脏 IP 摘除数量）
  - `ferry_egress_upstream_tls_handshake_duration_seconds{pool_tier}`（对比动态/匿名出口与固定出口的握手延迟与 PMTU 异常）

### 5.2 高频调度问题速查

1. **Ingress 边缘出现大量 `ING_TLS_KEYLESS_OVERLOADED`**：优先检查 `ferry_ingress_pre_tls_blocked_total` 与 `ssl_reject_unknown_sni` 是否开启，确认是否有未授权网段/国家扫描器穿透了 Pre-TLS 准入直接打到 `ferry-keyless`。
2. **固定出口 IP 访问上游突发 `Cannot assign requested address` / 连接超时**：检查单 IP 对同一目标的并发连接数是否逼近源端口上限，开启 Keep-Alive 复用或迁移至 `static_cidr` 固定出口网段。
3. **动态/匿名出口频繁出现特定 CDN 域名 TLS 握手超时**：排查是否因出口 IP 变更调度到下发大体积 SAN 证书的 CDN 节点叠加隧道低 MTU 导致 PMTU 黑洞（按 [TLS 大体积证书排查手册](runbook-tls-large-certificate.md) 四步法验证）。
