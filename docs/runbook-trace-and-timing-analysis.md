# `Server-Timing` 与黑匣子耗时拆账排障指南（Trace & Timing Analysis）

> **核心目标**：面对“接口变慢、偶发超时、业务方质疑代理网关拖慢速度、跨多层代理不知卡在哪一跳”等高频场景，利用 Ferry（`ferry-trace`）输出的 **W3C `Server-Timing`**、**RFC 9209 `Proxy-Status`** 与 **`FlightRecorder` 黑匣子**，在 **10 秒内完成毫秒级耗时拆账与精准定责**。
> **关联文档**：[状态码与阶段参考手册](reference/task-stages-and-reason-codes.md) · [13-observability-and-tracing-design.md](13-observability-and-tracing-design.md) · [Ingress 排障手册](runbook-ingress-troubleshooting.md) · [Egress 排障手册](runbook-egress-troubleshooting.md)

---

## 1. 核心排障方法论：五段式“耗时拆账法”

任何一条经过网关（无论是 Ingress 反向代理还是 Egress 出站正向代理）的请求，总耗时都可以精确切分为 **5 本账**：

```mermaid
flowchart LR
    A["① 客户端 ↔ 网关<br/>(curl total - ferry.total)"] --> B["② 网关自身 CPU<br/>(parse/match/plugin/ssrf)"]
    B --> C["③ 名字解析与外审<br/>(dns_resolve / audit_upstream)"]
    C --> D["④ 目标建连 RTT<br/>(escaper_dial / upstream_connect)"]
    D --> E["⑤ 远端处理与传输<br/>(http_forward / upstream_ttfb + transfer)"]
```

只要拿到一次请求的 `Server-Timing`，就不需要猜测“是不是网关慢了”或“是不是出口网络丢包了”——**哪一段数字大，问题 100% 就在哪一段**。

---

## 2. 如何发起一次分级单请求 X 光 Trace？（`X-Ferry-Trace: 0 | 1 | 2 | 3 | 4`）

为保证高并发生产环境零额外开销且响应头干净清爽，Ferry 默认只对 **4xx/5xx、被拦截请求、慢请求（≥ 500ms）** 自动录制黑匣子；对于日常流量与按需排障，支持类似 `ssh -v` / `-vv` / `-vvv` 的 **五级渐进式 `X-Ferry-Trace` 诊断等级**：**数值每加 1，多揭开一层内部决策信息**。

### 2.1 五级 `X-Ferry-Trace` 输出等级对照表

| 等级 | 请求头写法 | 额外返回的响应头 | 什么时候用这一级？ |
| :---: | :--- | :--- | :--- |
| **`0`**<br/>*(默认)* | 不传头（或 `0`） | • 正常 `2xx`/`3xx`：**仅 `x-request-id`**（默认不暴露 `x-powered-by`、`x-served-subcluster` 或空 `x-ferry-tags`）<br/>• 报错 `>= 400`：脱敏 `Safe` `proxy-status`（隐藏真实 `node_id` 与内部 IP） | 生产公网日常请求（零拓扑泄露） |
| **`1`**<br/>*(轻量耗时)* | `-H "X-Ferry-Trace: 1"` | `x-request-id` + **`x-trace-id`** + **`proxy-status`**（含 `next-hop="..."`） + 精简 **`server-timing`**（无 `;desc`） | **90% 日常慢请求拆账**、确认多跳转发路径与 `next-hop`，屏幕最清爽 |
| **`2`**<br/>*(选路与连接池)* | `-H "X-Ferry-Trace: 2"` | Level `1` 全部 + `server-timing` 附带 **`;desc="..."`** + **`x-ferry-diag`**（租户/路由/策略/子集群/连接复用 `reused\|new`/重试/缓存/缓冲模式） | 查**命中了哪条路由、走了哪个子集群、连接池有没有复用、是否误配 `buffered`** |
| **`3`**<br/>*(指纹与规则树)* | `-H "X-Ferry-Trace: 3"` | Level `2` 全部 + **`x-ferry-diag-client`**（真实 IP 来源、Geo、`JA4`/`JA4H` 设备指纹与异常项） + **`x-ferry-diag-match`**（逐条规则跳过原因 + Egress `dns=[...]` 解析 IP） | 查**为什么没命中预期路由、XFF 真实 IP 是否还原错、指纹是否触发反伪装、DNS 解析出了哪个 IP** |
| **`4`**<br/>*(底层网络/DNS/TLS)* | `-H "X-Ferry-Trace: 4"` | Level `3` 全部 + **`x-ferry-diag-net`**（DNS 解析器名 / `strategy` / 缓存 `HIT\|MISS`、出口 `iface`/`bind_ip`、TLS 模式 `passthrough\|mitm(in_process\|remote)\|bypass_pinned` 与实际拨号地址） | 查**自定义 DNS 缓存是否命中、多网卡出口绑定、`ferry-fcgen` / MITM 模式与底层拨号细节** |

### 2.2 三类代理场景的 `curl` 触发命令（可将 `1` 替换为 `2`、`3` 或 `4`）

```bash
# 场景 A：Ingress 反向代理 / API 网关（Level 1 精简耗时 / Level 2 选路决策 / Level 3 全量规则树）
curl -v -H "Host: api.example.com" -H "X-Ferry-Trace: 1" http://127.0.0.1:8080/v1/orders
curl -v -H "Host: api.example.com" -H "X-Ferry-Trace: 2" http://127.0.0.1:8080/v1/orders
curl -v -H "Host: api.example.com" -H "X-Ferry-Trace: 3" http://127.0.0.1:8080/v1/orders

# 场景 B：Egress 明文 HTTP 正向代理（使用 -H）
curl -v -x http://127.0.0.1:3128 -H "X-Ferry-Trace: 2" http://ifconfig.io

# 场景 C：Egress HTTPS CONNECT 隧道代理（关键：必须用 --proxy-header 发给代理握手！）
curl -v -x http://127.0.0.1:3128 --proxy-header "X-Ferry-Trace: 2" https://ifconfig.io
```

> [!IMPORTANT]
> - **默认零解密 `CONNECT` 密文隧道**：`curl -H` 的请求头是在 TLS 隧道建立后发给目标源站的，代理看不到；发给代理 `CONNECT` 握手阶段的染色头必须使用 **`--proxy-header "X-Ferry-Trace: <1|2|3>"`**。
> - **Selective MITM 按需解密域名**（开启 `[egress.mitm]` 且目标命中 `mitm_domains`）：Ferry 会终止并重加密 TLS，此时直接传内层 **`-H "X-Ferry-Trace: <1|2|3>"`** 即可在 HTTPS 响应头中看到内层 `mitm_http_parse`、`plugin_body:*`（Prompt DLP）与 `https_forward` 耗时。

### 2.3 同一接口在 Level `0` → `1` → `2` → `3` 下的真实响应头渐进对比

以 `curl http://127.0.0.1:8080/ping -v` 为例：

```http
# ① Level 0（默认公网请求：极简干净，零内部信息泄露）
< HTTP/1.1 200 OK
< content-type: text/plain; charset=utf-8
< x-request-id: 51210f72-c32e-4d2a-a4a7-47123521e918
< content-length: 5

# ② Level 1（-H "X-Ferry-Trace: 1"：4 个核心标准头，耗时总和严格 <= total）
< HTTP/1.1 200 OK
< x-request-id: f9d7b3e3-abe9-408d-982b-d3a2411857ca
< x-trace-id: 4bf92f3577b34da6a3ce929d0e0e4736
< proxy-status: ferry-docker-edge; next-hop="direct:ping"; received-status=200
< server-timing: ferry-docker-edge.client_identity;dur=0.03, ferry-docker-edge.route_match;dur=0.01, ferry-docker-edge.direct_response;dur=0.01, ferry-docker-edge.total;dur=0.06

# ③ Level 2（-H "X-Ferry-Trace: 2"：增加 Server-Timing ;desc 注解与 x-ferry-diag 选路/连接池摘要）
< x-ferry-diag: hop=1 tenant=commerce route=ping upstream=ping sub=- conn=none tries=0 cache=BYPASS mode=buffered tags=-
< server-timing: ferry-docker-edge.client_identity;dur=0.03;desc="ip=172.28.0.1 src=Direct country=-", ferry-docker-edge.route_match;dur=0.01;desc="ping -> ping", ferry-docker-edge.direct_response;dur=0.01;desc="status=200", ferry-docker-edge.total;dur=0.06

# ④ Level 3（-H "X-Ferry-Trace: 3"：再增加客户端身份/指纹摘要与逐条路由评估轨迹）
< x-ferry-diag-client: ip=172.28.0.1(direct) geo=-/- user=- fp=curl(cli) ja4=- ja4h=ge11nn030000_... anom=-
< x-ferry-diag-match: canary_orders:skipped(path_mismatch) -> orders_v1:skipped(path_mismatch) -> ping:matched
```

---

## 3. 实战案例拆解：10 秒读懂一行真实的 `Server-Timing`

以一次真实的出站代理请求 `curl -x http://127.0.0.1:3128 ifconfig.io -v -H "X-Ferry-Trace: 1"` 返回头为例：

```http
< HTTP/1.1 200 OK
< Cf-Cache-Status: DYNAMIC
< Cf-Ray: a66ce343fa34f02d-SIN
< X-Request-Id: 6f99d2a0-df30-4ed0-89bf-54bf4e602975
< Proxy-Status: ferry-docker-edge; received-status=200
< Server-Timing: ferry-docker-edge.parse_target;dur=0.01,
                 ferry-docker-edge.policy_match;dur=0.01,
                 ferry-docker-edge.plugin_rate_guard;dur=0.01,
                 ferry-docker-edge.plugin_compliance_audit;dur=0.00,
                 ferry-docker-edge.dns_resolve;dur=2.12,
                 ferry-docker-edge.anti_ssrf;dur=0.00,
                 ferry-docker-edge.escaper_dial;dur=9.35,
                 ferry-docker-edge.http_forward;dur=257.55,
                 ferry-docker-edge.total;dur=269.56
```

### 逐项拆账分析

| 账目分类 | 对应 `Server-Timing` 字段 | 实测耗时 | 耗时占比 | 诊断结论 |
| :--- | :--- | ---: | ---: | :--- |
| **网关自身 CPU 开销** | `parse_target` + `policy_match` + `plugin_*` + `anti_ssrf` | **0.03 ms** | **0.01%** | 仅 30 微秒，**100% 排除 Ferry 网关策略匹配、限流锁竞争或反 SSRF 算法慢** |
| **DNS 解析开销** | `dns_resolve` | **2.12 ms** | 0.79% | 容器/本地 DNS 缓存响应极快，DNS 正常 |
| **出网 TCP 建连 RTT** | `escaper_dial` | **9.35 ms** | 3.47% | 本机到目标接入点（`Cf-Ray: ...-SIN` 新加坡 Cloudflare 边缘）TCP 三次握手仅 9.35ms，**本地出网物理带宽与路由极佳** |
| **远端服务响应耗时** | `http_forward` | **257.55 ms** | **95.54%** | **真正的耗时大头**！结合 `Cf-Cache-Status: DYNAMIC` 可知 Cloudflare 边缘未命中缓存，跨洋回 `ifconfig.io` 源站耗时 ~250ms |
| **网关端到端总计** | `total` | **269.56 ms** | 100% | 账目闭合，直接定责远端动态回源延迟，非代理与本地网络问题 |

### 3.2 HTTPS `CONNECT` 隧道三级渐进实测对照（以 `https://aid.run/json` 为例）

对 HTTPS 代理请求使用 `--proxy-header "X-Ferry-Trace: 1|2|3"`，可以逐级展开 `CONNECT 200 OK` 建隧阶段的完整内部信息：

#### Level 1：纯耗时拆账（`--proxy-header "X-Ferry-Trace: 1"`）
```http
< Server-Timing: ferry-docker-edge.parse_target;dur=2.89,
                 ferry-docker-edge.policy_match;dur=0.01,
                 ferry-docker-edge.plugin_rate_guard;dur=0.12,
                 ferry-docker-edge.plugin_compliance_audit;dur=0.03,
                 ferry-docker-edge.dns_resolve;dur=23.26,
                 ferry-docker-edge.anti_ssrf;dur=0.00,
                 ferry-docker-edge.escaper_dial;dur=49.37,
                 ferry-docker-edge.total;dur=75.82
```
- **怎么读**：`total = 75.82 ms`（建隧完成前，不含后续隧道内端到端 TLS 握手）。Ferry 自身策略 + 插件 + Anti-SSRF 仅 `0.16 ms`，**96% 耗时在外部网络**（`dns_resolve` 23.26 ms + 到目标机房 TCP 握手 RTT `escaper_dial` 49.37 ms）。

#### Level 2：增加阶段 `;desc` 与一行链路摘要 `X-Ferry-Diag`（`--proxy-header "X-Ferry-Trace: 2"`）
```http
< Server-Timing: ferry-docker-edge.parse_target;dur=0.03;desc="aid.run:443",
                 ferry-docker-edge.policy_match;dur=0.01;desc="public_apis -> direct_internet",
                 ferry-docker-edge.plugin_rate_guard;dur=0.04,
                 ferry-docker-edge.plugin_compliance_audit;dur=0.01,
                 ferry-docker-edge.dns_resolve;dur=99.00;desc="ips=[66.241.124.125,2a09:8280:1::42:1d9b]",
                 ferry-docker-edge.anti_ssrf;dur=0.00;desc="clean_public_ip",
                 ferry-docker-edge.escaper_dial;dur=47.95;desc="66.241.124.125:443",
                 ferry-docker-edge.total;dur=147.09
< X-Ferry-Diag: hop=1 listener=corp_proxy policy=public_apis escaper=direct_internet(direct) dst=aid.run:443 conn=tunnel ssrf=checked
```
- **怎么读**：直接看到命中的策略与出口（`public_apis -> direct_internet`）、解析出的双栈 IP（`66.241.124.125` 与 IPv6）以及实际拨号 IP（`66.241.124.125:443`）。此处一眼看出 `dns_resolve = 99.00 ms` 占了总耗时的 67%，通过配置 `[egress.dns.resolver]` 开启内存 TTL 缓存后，命中缓存可将 `dns_resolve` 压至 `< 0.1 ms`。

#### Level 3：增加客户端指纹画像与策略决策轨迹（`--proxy-header "X-Ferry-Trace: 3"`）
```http
< Server-Timing: ferry-docker-edge.parse_target;dur=0.04;desc="aid.run:443",
                 ferry-docker-edge.policy_match;dur=0.01;desc="public_apis -> direct_internet",
                 ferry-docker-edge.plugin_rate_guard;dur=0.03,
                 ferry-docker-edge.plugin_compliance_audit;dur=0.00,
                 ferry-docker-edge.dns_resolve;dur=24.11;desc="ips=[66.241.124.125,2a09:8280:1::42:1d9b]",
                 ferry-docker-edge.anti_ssrf;dur=0.00;desc="clean_public_ip",
                 ferry-docker-edge.escaper_dial;dur=40.58;desc="66.241.124.125:443",
                 ferry-docker-edge.total;dur=64.82
< X-Ferry-Diag: hop=1 listener=corp_proxy policy=public_apis escaper=direct_internet(direct) dst=aid.run:443 conn=tunnel ssrf=checked
< X-Ferry-Diag-Client: ip=192.168.172.1(direct) geo=-/- user=- fp=curl(cli) ja4=- ja4h=co11nn030000_50df6b4fff1c_000000000000 anom=-
< X-Ferry-Diag-Match: public_apis:matched | dns=[66.241.124.125,2a09:8280:1::42:1d9b]
```
- **怎么读**：
  - `X-Ferry-Diag-Client`：给出客户端真实源 IP（`192.168.172.1(direct)`）、Geo、认证用户、客户端家族（`fp=curl(cli)`）、`CONNECT` 明文 HTTP 请求的 **JA4H 指纹**（`co`=CONNECT、`11`=HTTP/1.1、`nn`=无 Cookie/Referer、`03`=3 个头）及指纹异常标记（`anom=-`）；因 `CONNECT` 阶段尚未进入 TLS 握手，此时 `ja4=-`（隧道建立后的被动 TLS 嗅探指纹异步写入黑匣子）。
  - `X-Ferry-Diag-Match`：给出完整的策略匹配轨迹（`public_apis:matched`）与 DNS 解析 IP 列表。

#### Level 4：增加底层网络、DNS 缓存命中与 TLS 模式画像（`--proxy-header "X-Ferry-Trace: 4"`）
```http
< X-Ferry-Diag-Net: dns=resolver(prefer_ipv4),HIT egress=default tls=passthrough dialed=66.241.124.125:443
```
- **怎么读**：
  - `dns=resolver(prefer_ipv4),HIT`：直接确认本次走了自定义 `[egress.dns.resolver]`、策略为 `prefer_ipv4`，且命中了内存 TTL 缓存（`HIT`；首次冷查询显示 `MISS`，未配自定义 DNS 时显示 `system`）。
  - `egress=default`：出口网卡/源 IP 绑定状态（配置了 `[egress.escapers.interface]` 时显示 `iface=eth0` 或 `iface=eth0,bind=...`）。
  - `tls=passthrough`：当前 TLS 模式（`passthrough` 密文直通、`mitm(in_process)` / `mitm(remote)` 选择性解密、`bypass_pinned` Apple 硬豁免、`plain` 明文 HTTP）。

---

## 4. “看哪个数字飙升就查哪里”——全阶段定责速查表

在日常排障中，直接找出耗时占比最高的那一项，对照下表即可直达根因：

| 飙升的阶段字段 | 所属域 | 代表什么变慢了 | 常见根因与排查动作 |
| :--- | :---: | :--- | :--- |
| `route_match` / `policy_match` | 双域 | 路由/策略匹配 CPU 偏高 | 检查是否在极低优先级规则上写了超长复杂正则 Condition DSL（域名与前缀均已是 Trie 索引，正常应 `< 0.05ms`） |
| `plugin_<name>` | 双域 | 某个插件主动等待或阻塞 | ① `rate_limit` 配置了 `algorithm = "gcra"` 且 `nodelay = false`（触发平滑排队限速）；<br/>② 请求误触 `honeypot` 插件触发了 `tarpit_delay_ms` 焦油坑延迟（战时态势下延迟翻倍） |
| `cache_lookup` | Ingress | 缓存层等待时间长 | 高并发冷启动命中了 `Singleflight` 回源合并（`COALESCED_HIT`），Follower 正在等待唯一 Leader 从上游拉回数据 |
| `audit_upstream` | Ingress | 入源合规审查慢 | 外部 `ICAP REQMOD` 服务器处理慢或连接超时（检查 `[audit.icap] timeout_ms` 与 `/api/audit/stats` 的 `ingress_icap_errors`） |
| `dns_resolve` | Egress | 代理节点 DNS 解析慢（如 `1000ms`~`5000ms`） | ① 容器 `/etc/resolv.conf` 首台 nameserver 不可达导致超时重传；<br/>② 内网 CoreDNS 负载高；<br/>③ 双栈环境下 IPv6 AAAA 记录查询超时 |
| `escaper_dial` | Egress | 出网 TCP 握手慢（注：若命中 `HttpKeepAlivePool` 连接池复用则显示 `0.00ms` 且详情标注 `reused=true`） | ① 出口带宽打满丢包触发 TCP SYN 重传（常表现为 `1000ms` / `3000ms` 台阶值）；<br/>② 目标防火墙丢包；<br/>③ 若为 `ProxyChain` 模式，则是**连父级代理 + 父级代理 `CONNECT` 目标**耗时高 |
| `upstream_attempt#1` + `attempt#2` | Ingress | 发生了上游失败重试 | 第一个后端实例建连超时或返回 502/503，网关自动重试了第二个实例（打开黑匣子查看 `attempts[]` 即可找到故障实例 IP 并摘除） |
| `upstream_ttfb` / `http_forward` | 双域 | TCP 连上很快，但**对端迟迟不吐数据** | 上游业务服务 DB 慢查询/线程池满/GC 停顿，或外部第三方 API / CDN `DYNAMIC` 回源慢 |
| `response_transfer` | Ingress | 首字节很快，但**读完整个响应体很慢** | ① 响应体体积大或开启了 `limit_rate_bytes` 下行带宽限速；<br/>② **AI / SSE 流式接口误配了 `buffering = "buffered"`**，网关被迫等整个流结束才一次性返回（改为 `"streaming"` 即解） |
| `curl` 总耗时 >> `ferry.total` | 双域 | 网关内部很快，慢在**客户端到网关之间** | 客户端本地 DNS 解析慢、客户端到网关的 Wi-Fi/办公网/公网入口丢包，或前置 SLB/CDN 排队 |

---

## 5. 多级级联代理（Multi-Hop `ProxyChain` / 多层 Ingress）排错指南

在跨国集团或内外网隔离环境中，请求经常要穿过 **两级甚至三级级联代理**。例如典型的三级 Egress 出海拓扑：

`客户端 → E1 (ferry-corp-bj) --[ProxyChain]--> E2 (ferry-dmz-hk) --[ProxyChain]--> E3 (ferry-exit-sg) → ifconfig.io`

### 5.1 为什么 HTTPS 隧道也能拿到整条代理链路的信息？

虽然 `CONNECT 200` 之后的业务数据是端到端 TLS 密文，但 **`ProxyChain` 每一跳建立隧道时发出的 `CONNECT host:port HTTP/1.1` 握手本身是明文 HTTP**：
1. **正向透传**：`E1` 向 `E2` 发 `CONNECT` 时自动注入 `X-Request-Id`、`traceparent`、`X-Ferry-Hop`、`X-Ferry-Via` 及 `X-Ferry-Trace`；`E2` 同理继续透传给 `E3`。
2. **反向叠加回带**：`E3` 在 `CONNECT` 响应头中写下自己的 `Proxy-Status` 与 `Server-Timing` → `E2` 解析后把自身条目追加在后面返回给 `E1` → `E1` 再追加自身条目返回给客户端。

因此，**无论是 HTTP 还是 HTTPS，只要带上 `X-Ferry-Trace: 1`，一次请求就能把整条链路上所有 Ferry 代理节点的状态和耗时全部带回来**。

---

### 5.2 多级 `Proxy-Status` 三种实测形态与定责读法

RFC 9209 规定 `Proxy-Status` 是一个按回包顺序排列的列表：**最左边是离目标源站最近的最后一跳（出口跳），最右边是离客户端最近的第一跳（入口跳）**。

#### 形态一：携带 `X-Ferry-Trace: 1` 且全链路放通（`200 OK`）—— 核对实际出口路由
```http
< Proxy-Status: ferry-exit-sg; received-status=200,
                ferry-dmz-hk; received-status=200,
                ferry-corp-bj; received-status=200
```
- **排障读法**：**从右往左读就是流量的真实转发路径**（`ferry-corp-bj → ferry-dmz-hk → ferry-exit-sg`）。
- **典型用途**：跨国策略变更后，一眼验证“这个国家/部门的流量到底有没有按预期走到新加坡出口 `ferry-exit-sg`，还是误走了香港直出”。

#### 形态二：携带 `X-Ferry-Trace: 1`，中间或末端某一跳拦截/报错 —— 1 秒锁定故障跳
```http
< HTTP/1.1 403 Forbidden
< Proxy-Status: ferry-exit-sg; error=destination_ip_prohibited; next-hop="169.254.169.254:80"; details="EGR_SSRF_PRIVATE_IP: anti-SSRF blocked...",
                ferry-dmz-hk; received-status=403,
                ferry-corp-bj; received-status=403
```
- **排障读法**：找带有 **`error=...`** 的那一项！
  - 最左侧 `ferry-exit-sg` 带有 `error=destination_ip_prohibited` 和 `EGR_SSRF_PRIVATE_IP` → **它就是真正执行拦截/发生故障的第一现场**；
  - 右侧 `ferry-dmz-hk` 和 `ferry-corp-bj` 均显示 `received-status=403` → 说明这两级代理自身完全正常，只是把上游返回的 `403` 原样透传回来。
- 若是第 2 跳 `ferry-dmz-hk` 白名单拒绝（根本没走到第 3 跳），则列表只会包含前两跳：
  ```http
  < Proxy-Status: ferry-dmz-hk; error=access_denied; details="EGR_POLICY_NO_MATCH: ...",
                  ferry-corp-bj; received-status=403
  ```
  **彻底终结跨机房、跨团队“到底是谁的代理把流量拦了”的扯皮。**

#### 形态三：未携带 `X-Ferry-Trace`（默认安全模式 `Safe`）—— 防机房拓扑泄露
- **正常 `200`**：不输出 `Proxy-Status`，外部或普通终端无法窥探内部挂了几级代理、机房如何命名。
- **发生错误**：入口跳 `E1` 自动抹去内部多跳节点名，折叠为单条脱敏状态并附带全局关联 ID：
  ```http
  < HTTP/1.1 403 Forbidden
  < X-Request-Id: 6f99d2a0-df30-4ed0-89bf-54bf4e602975
  < Proxy-Status: ferry; error=http_response_error; details="EGR_CHAIN_PARENT_REJECT (6f99d2a0-df30-4ed0-89bf-54bf4e602975)"
  ```
  报障用户只需提供这个 `X-Request-Id`，运维即可用 `ferry-ctl trace` 跨节点拉出完整三级黑匣子（每台节点内部黑匣子在报错时均已自动落盘）。

---

### 5.3 多级 `Server-Timing` 逐跳减法：精确拆出每一段跨地域专线 RTT

三级级联下，`Server-Timing` 同样会把三台代理的计时拼成一行：

```http
< Server-Timing: ferry-exit-sg.dns_resolve;dur=2.10, ferry-exit-sg.escaper_dial;dur=8.40, ferry-exit-sg.total;dur=10.55,
                 ferry-dmz-hk.escaper_dial;dur=24.30, ferry-dmz-hk.total;dur=24.45,
                 ferry-corp-bj.escaper_dial;dur=58.10, ferry-corp-bj.http_forward;dur=245.00, ferry-corp-bj.total;dur=303.20
```

利用嵌套包含关系（上一跳的 `escaper_dial` 包含了下一跳的 `total` + 两跳之间的网络握手与 `CONNECT` 往返），直接用减法拆出每段物理链路耗时：

1. **新加坡出口跳 `exit-sg` → 目标站点**：DNS `2.10 ms` + 目标 TCP 建连 `8.40 ms`（合计 `exit-sg.total = 10.55 ms`）；
2. **香港 `dmz-hk` ↔ 新加坡 `exit-sg` 专线耗时**：`dmz-hk.escaper_dial (24.30) - exit-sg.total (10.55) =` **`13.75 ms`**；
3. **北京 `corp-bj` ↔ 香港 `dmz-hk` 专线耗时**：`corp-bj.escaper_dial (58.10) - dmz-hk.total (24.45) =` **`33.65 ms`**；
4. **隧道打通后远端 HTTP 响应耗时**：`corp-bj.http_forward =` **`245.00 ms`**。

> **哪一段跨境专线抖动、哪一跳 DNS 慢、还是最终目标网站慢，四段数字一次算清。**

---

### 5.4 多级级联常见注意事项（避坑清单）

1. **中间混有非 Ferry 第三方代理（如 Squid / Nginx）**：
   - 第三方老旧代理不认识 RFC 9209，不会往 `Proxy-Status` 里写它自己的名字，但**它前后的 Ferry 节点依然会正常显示**（如果第三方代理剥离了自定义头，可在其配置中放行 `Proxy-Status` / `Server-Timing` / `X-Ferry-*`）。
2. **跨公网级联时的 X 光鉴权白名单（`XRayVerifier`）**：
   - 默认情况下，`XRayVerifier` 信任环回与私网网段（`127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`fc00::/7`）发来的明文 `X-Ferry-Trace: 1`；
   - 如果 `E1` 与 `E2` 之间走的是**公网 IP** 互联，记得把 `E1` 的公网出口 IP 加入 `E2` 的受信任网段，或统一使用 HMAC 签名的 `X-Ferry-Trace: ts=...;sig=...`，否则 `E2` 会把公网明文 `X-Ferry-Trace: 1` 当作未授权探测而降级为 `Safe` 模式。
3. **级联成环保护（`508 Loop Detected`）**：
   - 若配置失误导致 `E1 → E2 → E1` 循环转发，Ferry 会通过 `X-Ferry-Via` 立即识别环路并返回 `508 Loop Detected`（`EGR_PROXY_LOOP` / `ING_PROXY_LOOP`），不会耗尽连接池。

---

## 6. 告别肉眼读长字符串：4 种可视化查看方式

### 方式一：内置 Web Dashboard 黑匣子甘特图（最直观）
浏览器访问 **`http://127.0.0.1:9090/traces`**（顶部点击 `Traces 黑匣子` 标签页）：
- 左侧按方向（`Ingress`/`Egress`）、状态码、死因码筛选，或直接粘贴 `X-Request-Id`；
- 点击该请求，右侧直接渲染 **横向彩色阶段瀑布条**，并附带 `Server-Timing` 里装不下的深层上下文（**DNS 解析出的全部 IPv4/IPv6 地址列表、规则逐条跳过原因、上游每次重试的目标 IP 与脱敏前后的请求/响应头**）。

### 方式二：`ferry-ctl trace` 终端 ASCII 瀑布树（支持多节点自动拼接）
```bash
# 查看最近落入黑匣子的轨迹列表
ferry-ctl trace --admin 127.0.0.1:9090

# 按 X-Request-Id 或 Trace-ID 渲染单节点阶段瀑布图
ferry-ctl trace 6f99d2a0-df30-4ed0-89bf-54bf4e602975 --admin 127.0.0.1:9090

# 多层 Ingress / 多层 Egress 场景：并行拉取多台网关并按 hop 自动拼成一棵嵌套瀑布树
ferry-ctl trace <trace_id> --admins http://corp-bj:9090,http://dmz-hk:9090 --admin-token "$FERRY_ADMIN_TOKEN"

# 公网安全 X 光诊断：签发带时效校验与指定等级（1/2/3）的 HMAC-SHA256 X-Ferry-Trace 令牌
ferry-ctl trace-token --secret "env://FERRY_TRACE_SECRET" --level 1
ferry-ctl trace-token --secret "env://FERRY_TRACE_SECRET" --level 2
ferry-ctl trace-token --secret "env://FERRY_TRACE_SECRET" --level 3
ferry-ctl trace-token --secret "env://FERRY_TRACE_SECRET" --level 4
```

### 方式三：`ferry-ctl tap` 零常态开销实时流式抓包（无需业务改 Header）
当线上客户端无法手工注入 `X-Ferry-Trace` 头时，可直接从控制面开启带 TTL 自动过期的实时 NDJSON 旁路抓包（无订阅时 0 内存分配，且临时 `2xx` 抓包流水不会挤占 500 条异常环形黑匣子）：
```bash
# 实时抓取线上经过 Egress 访问 ifconfig.io 的全部请求及各阶段毫秒耗时（30 秒自动停流）
ferry-ctl tap --admin 127.0.0.1:9090 --direction egress --host ifconfig.io --ttl-secs 30

# 查看全站标准化 ING_*/EGR_* 原因码汇总排行
curl -s http://127.0.0.1:9090/api/traces/summary | jq .
```

### 方式四：浏览器 DevTools 原生渲染
对于前端网页或接口请求，打开 Chrome / Edge **开发者工具 (F12) → Network → 点击对应请求 → Timing 标签页**，滑到最底部 `Server Timing` 区域，浏览器会自动把 Ferry 返回的每一段耗时渲染成标准彩色进度条。
