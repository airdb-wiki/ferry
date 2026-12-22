# `1.1.1.1` vs `8.8.8.8` 深度对比与 EDNS / ECS 原理解析

> **核心目标**：厘清常见误区——`1.1.1.1` 并非不支持 EDNS，而是**支持 EDNS0 但刻意不支持 ECS（EDNS Client Subnet）**。本文系统讲解 EDNS / ECS 的工作机制，从隐私、解析速度、CDN 调度精度、协议特性等维度全面对比 Cloudflare `1.1.1.1` 与 Google `8.8.8.8`，并给出 Ferry 代理网关（Egress DNS）中的实战选型与 `dig` 验证方法。
> **关联文档**：[网络延迟与路由路径排查手册](../runbook-network-latency-troubleshooting.md) · [全球网络延迟参考矩阵](global-network-latency-matrix.md) · [Egress 配置参考](egress-config.md)

---

## 1. 一句话先破除常见误区：EDNS0 ≠ ECS

日常运维中常听到“`1.1.1.1` 不支持 EDNS”，这个说法并不严谨，实际涉及两个不同的概念：

- **EDNS0（RFC 6891，Extension Mechanisms for DNS）**：DNS 协议的通用扩展框架。**`1.1.1.1` 和 `8.8.8.8` 均完整支持 EDNS0**（用于突破传统 UDP 512 字节限制、支持 DNSSEC 等）。
- **ECS（RFC 7871，EDNS Client Subnet，Option Code `8`）**：只是 EDNS0 框架下的**其中一个具体选项**，用于在递归 DNS 向权威 DNS 查询时，附带客户端的 IP 网段前缀（如 IPv4 `/24`、IPv6 `/56`）以辅助 CDN 就近调度。
  - **`8.8.8.8`（Google）**：**支持 ECS**（向支持的权威 DNS 透传截断后的客户端网段），换取更精准的 CDN 地理/运营商调度；
  - **`1.1.1.1`（Cloudflare）**：**明确不支持/不透传 ECS**（出于隐私保护与缓存效率考量），改用自身遍布全球的密集 Anycast 节点出口 IP 让权威 DNS 推断用户位置。

---

## 2. 什么是 EDNS 与 ECS（EDNS Client Subnet）？

### 2.1 EDNS0（RFC 6891）：给古老的 DNS 协议“打补丁”

1987 年设计的经典 DNS 协议基于 UDP，单包上限仅有 **512 字节**，且头部标志位几乎用尽。随着 IPv6（`AAAA`）、DNSSEC（大体积签名）和海量 `TXT`/`SRV` 记录的普及，512 字节远远不够。

**EDNS0** 在不破坏老旧兼容性的前提下，通过在 DNS 报文的 `Additional`（附加段）中插入一条特殊的 **`OPT` 伪记录（Pseudo-RR）** 实现了四大能力：

| 扩展能力 | 说明 |
| :--- | :--- |
| **突破 512 字节 UDP 限制** | 允许客户端声明更大的 UDP 接收缓冲区（现代推荐值通常为 **`1232` 字节**，避免 IPv4/IPv6 分片） |
| **DNSSEC 支持（`DO` 位）** | 通过 `DO`（DNSSEC OK）标志位告知服务器客户端支持验证 DNSSEC 签名记录 |
| **扩展状态码（RCODE）** | 将原本 4 位（仅 16 种）的错误码扩展至 12 位 |
| **TLV 可扩展选项（Options）** | 以 `Option-Code + Length + Data` 形式承载新特性，例如 **DNS Cookie（防放大攻击）**、**Padding（防流量分析）** 以及最受关注的 **ECS（Option 8）** |

### 2.2 ECS（RFC 7871）：解决“公共 DNS 导致的 CDN 绕路问题”

在早期互联网中，用户都使用本地运营商的 LocalDNS，权威 DNS（GSLB）只要看“是谁来问我”就能知道用户在哪个城市、哪个运营商，从而返回最近的 CDN 边缘 IP。

但当用户改用公共递归 DNS（如 `8.8.8.8` 或 `1.1.1.1`），或者**用户所在城市没有该公共 DNS 的节点**时，问题就来了：

```mermaid
flowchart TB
    subgraph WithECS["模式 A：支持 ECS（如 8.8.8.8）"]
        C1["用户 / 代理节点<br/>(上海 203.0.113.42)"] -->|"1. 查询 api.cdn.com"| R1["递归 DNS (8.8.8.8)<br/>出口位于香港/台湾"]
        R1 -->|"2. 携带 ECS=203.0.113.0/24"| A1["权威 DNS / GSLB"]
        A1 -->|"3. 按上海网段精准调度<br/>返回上海/华东 CDN IP"| R1
        R1 -->|"4. 返回就近 IP"| C1
    end

    subgraph WithoutECS["模式 B：不支持 ECS（如 1.1.1.1）"]
        C2["用户 / 代理节点<br/>(上海 203.0.113.42)"] -->|"1. 查询 api.cdn.com"| R2["递归 DNS (1.1.1.1)<br/>出口位于香港/美西"]
        R2 -->|"2. 不带 ECS<br/>仅暴露 1.1.1.1 出口 IP"| A2["权威 DNS / GSLB"]
        A2 -->|"3. 误以为用户在香港/美西<br/>返回海外 CDN IP"| R2
        R2 -->|"4. 返回偏远 IP（可能跨洲绕路）"| C2
    end
```

### 2.3 ECS 是一把双刃剑：为什么 Cloudflare 坚决不用？

| 维度 | 开启 ECS（如 `8.8.8.8`） | 关闭 ECS（如 `1.1.1.1`） |
| :--- | :--- | :--- |
| **CDN 就近调度精度** | **高**：即使递归 DNS 出口离用户很远（或跨运营商），权威 DNS 仍能按用户 `/24` 网段返回最近 CDN 节点 | **依赖递归节点密度**：若用户本地就有 `1.1.1.1` 节点则调度较准；若跨国/跨城访问 `1.1.1.1`，极易调度到远端 CDN |
| **用户隐私** | **较弱**：会向全球各个第三方权威 DNS 暴露用户的 `/24`（IPv4）或 `/56`（IPv6）来源网段 | **更强**：第三方权威 DNS 只能看到 Cloudflare 的递归出口 IP，看不到真实用户网段 |
| **递归 DNS 缓存命中率** | **较低（缓存碎片化）**：同一条域名记录必须按不同 `/24` 网段分别缓存，冷查询比例升高 | **极高**：同一边缘机房内所有用户共享一份缓存，解析延迟更低且更稳定 |

> [!NOTE]
> Google `8.8.8.8` 也并非对所有域名盲目发送 ECS——它维护着一份支持 ECS 的权威域名/服务商探测列表，只向确认支持 ECS 的权威服务器发送截断后的网段，并允许客户端通过显式发送 `ECS=0.0.0.0/0` 来关闭单次查询的 ECS 透传。

---

## 3. `1.1.1.1` vs `8.8.8.8` 全维度对比矩阵

| 对比维度 | Cloudflare DNS（`1.1.1.1`） | Google Public DNS（`8.8.8.8`） |
| :--- | :--- | :--- |
| **运营方与 ASN** | Cloudflare（`AS13335`） | Google（`AS15169`） |
| **IPv4 地址** | `1.1.1.1`、`1.0.0.1` | `8.8.8.8`、`8.8.4.4` |
| **IPv6 地址** | `2606:4700:4700::1111`、`::1001` | `2001:4860:4860::8888`、`::8844` |
| **EDNS0（RFC 6891）** | **支持**（默认 UDP 负载上限 `1232` 字节） | **支持**（默认 UDP 负载上限 `512`~`1232` 字节） |
| **ECS（RFC 7871）** | **不支持**（主动剥离/不透传客户端网段） | **支持**（默认透传 IPv4 `/24`、IPv6 `/56`） |
| **解析响应速度** | **全球最快梯队**（300+ 城市超密集边缘 Anycast + 无 ECS 缓存碎片） | **极快且稳定**（依托 Google 全球骨干网与高容量缓存） |
| **CDN 调度精准度** | 在 `1.1.1.1` 有本地 POP 的地区表现良好；跨地区/跨运营商（如中国大陆、部分亚太/拉美运营商）容易把 CDN 调度偏远 | **整体更精准**，对 Akamai、CloudFront、阿里云、Fastly 等依赖 GSLB/ECS 的 CDN 尤为友好 |
| **加密 DNS 协议** | DoH (`https://cloudflare-dns.com/dns-query`)、DoT (`1dot1dot1dot1.cloudflare-dns.com`)、DoQ | DoH (`https://dns.google/dns-query`)、DoT (`dns.google`)、DoQ（实验/部分支持） |
| **DNSSEC 验证** | 支持并默认开启 | 支持并默认开启 |
| **QNAME 最小化（RFC 7816）** | **支持**（向上级权威逐级隐藏完整子域名，进一步保护隐私） | 未严格全面启用（以兼容部分老旧权威服务器与性能优先） |
| **隐私与日志策略** | 承诺不向第三方出售数据，查询日志 24 小时内删除，且定期接受独立第三方隐私审计 | 临时详细日志（含源 IP）24~48 小时删除，会保留少量脱敏聚合遥测数据用于防攻击与运维 |
| **安全过滤变体** | 提供免费过滤版本：`1.1.1.2`（拦截恶意软件）、`1.1.1.3`（拦截恶意软件 + 成人内容） | 仅提供无过滤的纯净解析（不提供分类拦截变体） |
| **常见网络踩坑点** | 部分老旧企业内网/路由器私占了 `1.1.1.1` 作为局域网登录页 IP，导致冲突（可用 `1.0.0.1` 绕开） | 无私占冲突，但国内公网直连同样存在跨境丢包与 UDP 53 干扰 |

---

## 4. 实操验证：用 `dig` 亲手测出 EDNS 与 ECS 差异

### 4.1 验证 ECS 透传（以 Google 测试域名为例）

使用 `dig` 附带 `+subnet` 参数（模拟客户端来自特定 `/24` 网段），直接对比 `8.8.8.8` 与 `1.1.1.1` 的回包：

```bash
# 1) 向 8.8.8.8 查询，并传入模拟客户端网段（例如上海电信某网段）
dig @8.8.8.8 o-o.myaddr.l.google.com TXT +subnet=116.228.111.0/24

# 预期在 OPT PSEUDOSECTION 与 ANSWER 中看到 ECS 生效：
# ;; OPT PSEUDOSECTION:
# ; EDNS: version: 0, flags:; udp: 512
# ; CLIENT-SUBNET: 116.228.111.0/24/24
# ;; ANSWER SECTION:
# o-o.myaddr.l.google.com. 60 IN TXT "172.253.xxx.xxx"      <-- 8.8.8.8 出口 IP
# o-o.myaddr.l.google.com. 60 IN TXT "edns0-client-subnet 116.228.111.0/24"  <-- 成功透传！

# 2) 向 1.1.1.1 发起完全相同的查询
dig @1.1.1.1 o-o.myaddr.l.google.com TXT +subnet=116.228.111.0/24

# 预期在 OPT PSEUDOSECTION 中没有 CLIENT-SUBNET（或 scope=0），且 ANSWER 中只有 Cloudflare 出口 IP：
# ;; OPT PSEUDOSECTION:
# ; EDNS: version: 0, flags:; udp: 1232
# ;; ANSWER SECTION:
# o-o.myaddr.l.google.com. 60 IN TXT "172.71.xxx.xxx"       <-- 只有 1.1.1.1 出口 IP，无 ECS！
```

### 4.2 验证同一 CDN 域名在两个 DNS 下的实际调度与延迟差异

在排查“为什么连某个国外 API / CDN 特别慢”时，用两条命令即可做 A/B 对照：

```bash
# 1) 分别看 1.1.1.1 和 8.8.8.8 解析出来的目标 IP
dig +short @1.1.1.1 <target_domain>
dig +short @8.8.8.8 <target_domain>

# 2) 反查两个 IP 的 ASN 与地理归属（看谁离当前机器更近）
whois -h whois.cymru.com " -v <ip_from_1111>"
whois -h whois.cymru.com " -v <ip_from_8888>"

# 3) 直接用 curl --resolve 对比 TCP 建连 RTT
curl -o /dev/null -s -w '1.1.1.1 -> tcp=%{time_connect}s\n' --resolve <target_domain>:443:<ip_from_1111> https://<target_domain>/
curl -o /dev/null -s -w '8.8.8.8 -> tcp=%{time_connect}s\n' --resolve <target_domain>:443:<ip_from_8888> https://<target_domain>/
```

---

## 5. 在 Ferry 代理网关中的选型建议

在为 Ferry Egress 配置 `[egress.dns.resolver]`，或排查 Ingress 用户接入延迟时，可按以下优先级决策：

| 场景 | 推荐 DNS 选型 | 原因说明 |
| :--- | :--- | :--- |
| **海外云机房部署 Ferry Egress**（AWS / GCP / 阿里云国际等） | **首选云厂商 VPC 内网 DNS**（如 `169.254.169.253` / `100.100.2.136`） | 同机房解析 `< 1 ms`，且与代理机房同地域同 ASN，CDN 就近调度最准确 |
| **自建海外机房 / 多线 BGP 出口，且注重 CDN/API 建连低延迟** | **优先 `8.8.8.8`**（开启 Ferry 本地 TTL 缓存） | 借助 ECS 让 Akamai/CloudFront/全球 GSLB 按你真实的代理出口网段就近调度，避免被分到跨洲节点 |
| **隐私敏感场景 / 不希望第三方权威看到代理出口网段**（且机房本地有 Cloudflare POP） | **优先 `1.1.1.1`**（支持 DoH/DoT） | 不透传 ECS + 支持 QNAME 最小化，配合本地近距离 `1.1.1.1` POP 兼顾隐私与速度 |
| **中国大陆机房 / 国内办公网直连** | **不要直连 `1.1.1.1` 或 `8.8.8.8`**；使用**本地运营商 DNS 或国内公共 DNS**（`223.5.5.5` / `119.29.29.29`） | `1.1.1.1` 无大陆境内节点，解析国内域名会严重调度到海外；直连境外 UDP 53 还易受丢包与污染影响 |

> [!TIP]
> 在 Ferry 中配置自定义上游 DNS 后，记得通过 **`X-Ferry-Trace: 4`** 核验两件事：
> 1. `X-Ferry-Diag-Net` 显示 `dns=resolver(...),HIT`（确认内存 TTL 缓存生效，消除每次重复查询的几十毫秒开销）；
> 2. 结合 [全球网络延迟参考矩阵](global-network-latency-matrix.md) 检查 `escaper_dial` 是否符合代理机房到目标的物理基线——若远超基线，优先怀疑 DNS（如无 ECS）把目标域名解析到了跨洲 CDN 节点！
