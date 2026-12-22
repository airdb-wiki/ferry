# 网络延迟与路由路径排查手册（Ingress & Egress Latency Runbook）

> **核心目标**：当业务反馈“访问卡顿、首包慢、偶发超时”，且通过 `Server-Timing` 初步排除网关自身 CPU 开销后，如何系统化地评估**源地址到目的地址之间**的网络质量（RTT、抖动、丢包、ASN 路由与往返路径），判断延迟“好不好”、定位慢在哪一段，并分别针对 **Ingress（Client IP ↔ Ferry 入口）** 与 **Egress（Ferry 宿主机 ↔ 目的 IP）** 给出可落地的排查命令与优化动作。
> **关联文档**：[`Server-Timing` 耗时拆账指南](runbook-trace-and-timing-analysis.md) · [全球网络延迟参考矩阵](reference/global-network-latency-matrix.md) · [`1.1.1.1` vs `8.8.8.8` 与 EDNS/ECS](reference/dns-1111-vs-8888-and-edns.md) · [Ingress 排障手册](runbook-ingress-troubleshooting.md) · [Egress 排障手册](runbook-egress-troubleshooting.md) · [部署拓扑与双域流量调度](23-deployment-topology-and-traffic-scheduling-design.md) · [TLS 大体积证书与 PMTU 排查](runbook-tls-large-certificate.md)

---

## 1. 端到端网络视角：把“慢”切分为两段独立链路

经过 Ferry 代理网关的一次完整请求，在网络传输层天然被网关拆分为两段相互独立的 IP 路由与 TCP 链路：**Ingress 入站段**与 **Egress / 回源出站段**。

```mermaid
flowchart LR
    subgraph Ingress["Ingress 侧网络（入站段）"]
        C["Client IP<br/>(用户侧运营商 / ASN)"] -->|"去程 BGP / 路由"| I_NET["公网 / 专线 / IXP<br/>(可能含前置 SLB/CDN)"]
        I_NET -->|"TCP / TLS 接入"| F_IN["Ferry 入口监听 IP<br/>(边缘机房 ASN)"]
    end

    subgraph Proxy["Ferry 网关内部"]
        F_IN --> CORE["路由 / 策略 / 插件 / 审计<br/>(Server-Timing 可精确拆账)"]
        CORE --> F_OUT["Ferry 宿主机出口 IP<br/>(iface / bind_ip / 出口 ASN)"]
    end

    subgraph Egress["Egress / 回源侧网络（出站段）"]
        F_OUT -->|"DNS 调度 + 出网路由"| E_NET["出口运营商 / Transit / IXP<br/>(或 ProxyChain 级联专线)"]
        E_NET -->|"TCP 建连 / 转发"| DST["目的地址 IP<br/>(目标源站 / CDN / API ASN)"]
    end
```

- **Ingress 侧网络**：**用户的 Client IP ↔ Ferry 服务器入口 IP** 之间的全过程，涉及客户端本地 DNS/GSLB 调度、用户侧运营商 ASN、中间 BGP 路由与互联节点（IXP/Transit）、前置 LB/CDN，以及**从 Ferry 返回用户的回程路由**。
- **Egress 侧网络**：**Ferry 代理宿主机（指定网卡 / `bind_ip`）↔ 目的地址 IP** 之间的全过程，涉及代理节点的 DNS 解析与双栈策略、出口宿主机所在 ASN、可能存在的多跳 `ProxyChain` 级联链路，以及到最终目标 IP 的往返 BGP 路由。

### 1.1 排查第零步：先用 `X-Ferry-Trace` 切分责任段，别盲测

在敲 `mtr` / `traceroute` 之前，先带 `X-Ferry-Trace: 4` 发一次请求（详见 [`Server-Timing` 耗时拆账指南](runbook-trace-and-timing-analysis.md)）：

```bash
# Ingress 场景：对比 curl 总耗时与响应头中的 ferry.total / upstream_connect
curl -o /dev/null -s -w 'dns=%{time_namelookup}s connect=%{time_connect}s tls=%{time_appconnect}s ttfb=%{time_starttransfer}s total=%{time_total}s\n' \
  -D - -H "Host: api.example.com" -H "X-Ferry-Trace: 4" https://<ferry_ingress_host>/v1/ping

# Egress HTTPS CONNECT 场景（用 --proxy-header 给代理看）
curl -v -x http://127.0.0.1:3128 --proxy-header "X-Ferry-Trace: 4" https://api.openai.com/v1/models
```

| 观测特征 | 故障域判定 | 应该查哪一段网络？ |
| :--- | :--- | :--- |
| 客户端 `time_connect` 偏高，或 `curl total >> ferry.total` | **Ingress 侧网络** | 查 **Client IP ↔ Ferry 入口 IP** 的双向路由、ASN 互联、丢包与 DNS 调度（见第 4 节） |
| `Server-Timing` 中 `dns_resolve` 飙升（如 > 100ms / 整秒级） | **Egress DNS** | 查代理宿主机 `/etc/resolv.conf`、上游 DNS 可达性与 IPv6 AAAA 超时（见第 5.2 节） |
| `Server-Timing` 中 `escaper_dial` 或 `upstream_connect` 飙升 | **Egress / 回源网络** | 查 **Ferry 宿主机出口 IP ↔ 目的 IP** 的路由、ASN、出口拥塞与多跳专线（见第 5 节） |
| `escaper_dial` 很小，但 `http_forward` / `upstream_ttfb` 很大 | **远端服务自身处理慢** | 网络建连正常，问题在目的源站应用处理、DB 查询或 CDN 回源（非网络链路问题） |

---

## 2. 怎么判断网络延迟“好不好”？（量化标尺）

评估一条网络链路不能只看一次 `ping` 的平均值，必须同时看 **基线 RTT（相对物理距离）**、**抖动（Jitter / StDev）** 和 **丢包率（Packet Loss）** 三个维度。

### 2.1 物理距离与 RTT 经验基线

光在光纤中的传播速度约为真空光速的 2/3（约 `200 km/ms`），因此**单向理论下限约 `0.5 ms / 100 km`，往返 RTT 理论下限约 `1 ms / 100 km`**；叠加光纤绕行系数（通常 1.3~1.6 倍）与路由器转发开销，可按以下经验基线判断链路是否健康：

| 地理跨度 / 场景 | 优秀（专线 / 直连 / 优化路由） | 正常（常规公网） | 警戒 / 疑似绕路或拥塞 |
| :--- | :---: | :---: | :---: |
| **同机房 / 同可用区（AZ）** | `< 0.5 ms` | `0.5 ~ 2 ms` | `> 5 ms` |
| **同城跨机房 / 跨运营商** | `1 ~ 5 ms` | `5 ~ 15 ms` | `> 30 ms`（常见跨网绕第三地） |
| **同国跨省 / 跨区域**（如京↔沪、美西↔美东） | `25 ~ 45 ms`（中国）/ `60 ~ 75 ms`（美东西） | `40 ~ 70 ms` / `75 ~ 95 ms` | `> 100 ms` / `> 120 ms` |
| **近邻跨境**（如华南↔香港、中国↔新加坡/东京） | `10 ~ 55 ms` | `55 ~ 90 ms` | `> 130 ms`（常见绕美国再回亚洲） |
| **跨太平洋**（中国/东亚 ↔ 美西） | `120 ~ 160 ms` | `160 ~ 210 ms` | `> 250 ms`（晚高峰丢包或绕欧） |
| **跨大西洋 / 欧亚**（东亚 ↔ 欧洲） | `140 ~ 190 ms`（陆缆/优化） | `200 ~ 280 ms`（海缆） | `> 320 ms`（常见绕美西+美东） |

> [!TIP]
> **快速判断“绕路”的直觉公式**：如果两个城市直线距离 2,000 km，理论光纤 RTT 约 `25 ~ 35 ms`；实测却高达 `180 ms`，几乎可以确定发生了**跨洲绕路（Detour）**或**严重排队拥塞（Bufferbloat）**。如需核对具体国家/城市（如香港↔新加坡、新加坡↔欧洲、香港↔美西等）的精确基准值，请直接查阅 [全球主流国家与大洲网络延迟参考矩阵](reference/global-network-latency-matrix.md)。

### 2.2 抖动（Jitter）与丢包率（Loss）红线

对基于 TCP 的 HTTP/HTTPS 代理业务而言，**丢包比单纯高 RTT 的破坏力大得多**：

- **抖动（`StDev` / `Wrst - Best`）**：
  - 优秀：`StDev < 2 ms` 且 `Wrst` 不超过 `Avg` 的 1.5 倍；
  - 异常：`Avg` 只有 40ms，但 `Wrst` 频繁飙到 `200ms+`，说明中间某跳存在**队列拥塞（Bufferbloat）**或 **ECMP 多路径负载不均**（部分哈希流走到劣化链路）。
- **丢包率（Packet Loss）**：
  - `0%`：健康；
  - `0.1% ~ 1%`：轻微劣化，P99 尾延迟明显抬升，大文件/流式吞吐开始下降；
  - `1% ~ 3%`：明显卡顿，TLS 握手与 TCP SYN 偶发触发 **1 秒 / 3 秒阶跃重传超时（RTO）**；
  - `> 3%`：业务侧体感极差，高概率出现大量 `504 Gateway Timeout` 或长连接断流。

---

## 3. 核心网络排查工具箱与读图防坑指南

### 3.1 `mtr`：同时看路径、ASN、RTT 与丢包的首选工具

相比单次 `ping` 或 `traceroute`，`mtr` 能持续探测每一跳的丢包和延迟分布。**线上排查优先用 TCP 模式（`-T -P 443`）并开启 ASN 显示（`-z`）**：

```bash
# 推荐标准命令：不反解域名(-n)、显示 ASN(-z)、报告模式(-r)、宽格式(-w)、发 100 个包(-c 100)
# 1) ICMP 模式（快速看全路径）
mtr -znrw -c 100 <target_ip>

# 2) TCP 模式（最贴近真实 HTTPS/代理流量，绕过目标禁 ICMP）
mtr -znrw -T -P 443 -c 50 <target_ip>

# 3) 指定源出口 IP 或网卡（多出口 IP / Egress 宿主机排查必用！）
mtr -znrw -T -P 443 -a <source_bind_ip> -c 50 <target_ip>
mtr -znrw -I <eth_interface> -c 50 <target_ip>
```

> [!NOTE]
> 如果需要更直观的地理城市与运营商中文标注，也可配合 `nexttrace <target_ip> --tcp --port 443` 或 `traceroute -A -T -p 443 <target_ip>` 交叉核验。

### 3.2 读懂 `mtr` 报告的 4 条黄金法则（90% 的误判源于此）

下面是一个典型的 `mtr -znrw -c 50` 样例输出：

```text
HOST: ferry-exit-hk                        Loss%   Snt   Last   Avg  Best  Wrst StDev
  1. AS???    10.0.0.1                      0.0%    50    0.4   0.4   0.3   0.8   0.1
  2. AS45102  47.246.xx.1                   0.0%    50    1.2   1.3   1.1   2.0   0.2
  3. AS1299   62.115.xx.xx                 34.0%    50    2.1   2.3   1.9   4.5   0.5   <-- ① 假丢包！
  4. AS1299   62.115.yy.yy                  0.0%    50   32.4  32.8  32.0  35.1   0.6   <-- ② 正常跨区跃升
  5. AS174    154.54.xx.xx                  6.0%    50  178.5 182.1 176.0 245.0  15.3   <-- ③ 真劣化起点！
  6. AS174    154.54.yy.yy                  6.0%    50  180.2 184.0 178.1 251.2  16.1
  7. AS13335  104.18.xx.xx                  6.0%    50  181.0 185.3 179.0 255.4  16.8   <-- 终点持续丢包
```

按以下 4 条法则解读，避免背黑锅或找错运营商：

1. **中间某跳丢包，但后续跳和终点为 `0%`（如第 3 跳 `34%` → 第 4 跳 `0%`）**：
   - **完全不是真丢包！** 核心路由器为了保护 CPU，会对回复 `ICMP Time Exceeded`（TTL=0）做控制面限速（CoPP），但对正常业务数据包的转发面（Data Plane）完全正常。**直接忽略该跳的 Loss%**。
2. **从某一跳开始丢包，并一直延续到最后一跳（如第 5 → 6 → 7 跳均为 `6%`）**：
   - **真正的丢包/拥塞起点就在第 5 跳（或第 4→5 跳的互联口）**！重点查看第 4 跳（`AS1299`）与第 5 跳（`AS174`）之间的 ASN 交界口是否晚高峰拥塞。
3. **某两跳之间 RTT 突然暴增且后续维持高位（如第 4 跳 `32ms` → 第 5 跳 `182ms`）**：
   - 正常情况下这是跨海光缆的物理距离跃升；但如果源和目的都在亚洲，却在第 5 跳飙到 `180ms`（且反解域名出现 `lax` / `sjc` 等美西机场码），说明**此处发生了跨洲绕路**。
4. **全程出现 `* * *`（`100% Loss`）但终点能通**：
   - 仅说明该跳路由器或防火墙静默丢弃了 ICMP TTL 超时包；如果终点也 `100% Loss`，请切换 TCP 模式（`mtr -T -P 443`）再测，因为大量公网服务器和云安全组禁用了 ICMP Echo。

### 3.3 查 ASN、IP 归属与 BGP 互联

发现异常跳的 IP 后，快速确认其归属 ASN 与运营商：

```bash
# 使用 Team Cymru 批量/单次反查 IP 对应的 ASN、网段、国家与机构名
whois -h whois.cymru.com " -v <ip_address>"

# 或通过 curl 快速查看单个 IP 的 ASN 与地理信息
curl -s https://ipinfo.io/<ip_address>/json
```

### 3.4 宿主机内核视角：用 `ss -ti` 看真实 TCP RTT 与重传

`mtr` 是主动探测包，而 **`ss -ti` 可以直接读取 Linux 内核对当前真实业务 TCP 连接的观测统计**，极其适合验证高并发下的真实延迟与丢包：

```bash
# 查看发往特定目的 IP（或来自特定 Client IP）的 TCP 连接底层指标
ss -ti dst <target_ip>
# 关键字段解读：
# rtt:48.2/2.1      -> 平滑 RTT 48.2ms / 抖动 rttvar 2.1ms
# retrans:0/12      -> 当前正在重传 0 个 / 该连接累计重传 12 次（非 0 说明链路存在丢包！）
# cwnd:10           -> 拥塞窗口（若长期被压在很小的值，说明链路持续丢包或未开 BBR）
# mss:1448 pmtu:1500 -> 检查 PMTU 是否异常偏小
# bbr:(bw:...)      -> 确认是否已启用 BBR 拥塞控制算法
```

---

## 4. Ingress 侧延迟排查实战（Client IP ↔ Ferry 服务器）

当客户端感觉访问 Ferry 很慢，但网关 `Server-Timing` 显示 `ferry.total` 很小（例如客户端耗时 `800ms`，网关内仅 `20ms`），说明慢在 **Client IP 到 Ferry 入口服务器之间**。

### 第一步：还原真实 Client IP 与归属 ASN

先确认用户到底是从哪个 IP、哪个运营商 ASN 连进来的，避免把前置 SLB/CDN 的 IP 误当成用户 IP：

```bash
# 带 Level 3 染色请求，直接查看 X-Ferry-Diag-Client 里的真实 IP、来源方式与地理信息
curl -s -D - -o /dev/null -H "Host: api.example.com" -H "X-Ferry-Trace: 3" https://<domain>/ping | grep -i x-ferry-diag

# 拿到真实 Client IP 后反查其 ASN
whois -h whois.cymru.com " -v <client_ip>"
```

- 如果 `X-Ferry-Diag-Client` 显示的是前置 LB 内网 IP，请先按 [Ingress 排障手册](runbook-ingress-troubleshooting.md) 补齐 `tenant.trusted_proxies`。

### 第二步：排查“去程”与“回程”双方向路由（防非对称路由陷阱）

公网 BGP 路由大量存在**非对称路由（Asymmetric Routing）**——用户到服务器（去程）走电信直连只用 30ms，但服务器回包给用户（回程）却绕道欧洲或拥塞链路用了 220ms。因为 **TCP RTT = 去程单向延迟 + 回程单向延迟**，只看客户端的 `mtr` 永远发现不了回程绕路！

1. **查去程（在用户客户端 / 同运营商拨测点执行）**：
   ```bash
   mtr -znrw -T -P 443 -c 50 <ferry_ingress_ip>
   ```
2. **查回程（在 Ferry 入口服务器上反向探测 Client IP）**：
   ```bash
   mtr -znrw -c 50 <client_ip>
   ```
3. **对照两边经过的 ASN 序列**：
   - 检查客户端 ASN（如电信 `AS4134`、联通 `AS4837`、移动 `AS9808`）与 Ferry 机房 ASN 之间是否存在**跨网绕行**（例如国内联通用户访问电信单线入口）、**跨境绕美**，或**去回程路径不一致**。

### 第三步：排查客户端 DNS / GSLB 调度偏差

很多时候用户觉得“入口慢”，是因为 DNS 把用户调度到了错误的机房：

```bash
# 在客户端执行，查看实际解析出的入口 IP 以及经过的 CNAME 链
dig +trace <your_domain>
dig @<client_local_dns> <your_domain>

# 对比客户端本地 DNS 与权威/公共 DNS 的解析结果差异
```

- **常见坑**：用户终端手工配了海外公共 DNS（如不支持 ECS 的 `1.1.1.1`），或者企业内网递归 DNS 未透传 **EDNS Client Subnet（ECS）**，导致 GSLB 误判用户位置，把华东用户调度到了海外或异地 Ferry 节点（详见 [`1.1.1.1` vs `8.8.8.8` 与 EDNS/ECS 原理解析](reference/dns-1111-vs-8888-and-edns.md)）。

### 第四步：排查入口 TLS 握手、PMTU 与内核参数

在客户端运行 `curl -w` 分段耗时，重点对比 `time_connect`（TCP 握手）与 `time_appconnect - time_connect`（TLS 握手）：

```bash
curl -o /dev/null -s -w 'dns=%{time_namelookup}s\ntcp_connect=%{time_connect}s\ntls_total=%{time_appconnect}s\nttfb=%{time_starttransfer}s\ntotal=%{time_total}s\n' \
  https://<your_domain>/ping
```

- 正常情况下，TLS 1.3 握手耗时约为 `1 × TCP RTT`（TLS 1.2 约为 `2 × TCP RTT`）。
- 如果 `tcp_connect` 仅 `30ms`，但 `tls_total - tcp_connect` 高达 `300ms+` 甚至超时：
  1. 排查服务端证书链是否过大叠加链路 **PMTU 黑洞**（大包被丢弃重传），详见 [TLS 大体积证书排查手册](runbook-tls-large-certificate.md)；
  2. 在 Ferry 入口机检查是否开启了 TCP BBR（`sysctl net.ipv4.tcp_congestion_control`）以及是否存在 SYN/Accept 队列溢出（`ss -lnt` 看 `Recv-Q`）。

---

## 5. Egress 侧延迟排查实战（Ferry 代理宿主机 ↔ 目的地址 IP）

当 `Server-Timing` 显示 `dns_resolve` 或 `escaper_dial`（以及 Ingress 回源场景下的 `upstream_connect`）耗时偏高时，说明问题出在 **Ferry 代理宿主机到目的地址 IP 之间**。

### 第一步：用 `X-Ferry-Trace: 4` 锁定“真实出口 IP”与“真实目的 IP”

同一台 Ferry 代理宿主机可能配置了多张网卡、多个出口 `bind_ip` 池，或者多条 `ProxyChain` 级联策略。排查前先拿到本次请求**精确落地的出口与目标 IP**：

```bash
# 明文 HTTP 正向代理
curl -v -x http://127.0.0.1:3128 -H "X-Ferry-Trace: 4" http://api.example.com/health

# HTTPS CONNECT 隧道代理（注意用 --proxy-header）
curl -v -x http://127.0.0.1:3128 --proxy-header "X-Ferry-Trace: 4" https://api.example.com/health
```

从响应头提取 4 个关键现场信息：
1. `Server-Timing` 中的 **`dns_resolve`**（DNS 解析耗时）与 **`escaper_dial`**（代理宿主机到目的 IP 的精确 TCP 握手耗时；若为 `0.00ms` 且 `X-Ferry-Diag` 显示 `conn=reused` 表示命中了连接池复用）；
2. `X-Ferry-Diag-Match` 中的 **`dns=[...]`**（解析出的全部 IPv4/IPv6 地址）；
3. `X-Ferry-Diag-Net` 中的 **`egress=...`**（实际绑定的出口 `iface` / `bind_ip`）与 **`dialed=...`**（实际拨号的 `dst_ip:port`）；
4. 如果走了多跳 `ProxyChain`，用 `Server-Timing` 逐跳减法先确认慢在 `E1 ↔ E2` 还是 `E2 ↔ Target`（详见 [多级 `Server-Timing` 逐跳减法](runbook-trace-and-timing-analysis.md#53-多级-server-timing-逐跳减法精确拆出每一段跨地域专线-rtt)）。

### 第二步：排查代理宿主机 DNS 调度与 IPv4/IPv6 双栈陷阱

在 Ferry 代理宿主机上直接复核 DNS 解析：

```bash
# 1) 查看当前系统 DNS 解析延迟与返回记录
dig <target_domain> A
dig <target_domain> AAAA

# 2) 反查解析出的目标 IP 归属 ASN 与机房位置，核对是否就近
whois -h whois.cymru.com " -v <dialed_dst_ip>"
```

**Egress 侧最高频的两类 DNS 延迟陷阱**：
- **上游 DNS 选错导致 CDN 跨洲调度**：例如代理机房在新加坡，但 `/etc/resolv.conf` 或 `[egress.dns.resolver]` 指向了位于美国的递归 DNS（或未开启 ECS），导致目标域名被解析到美西 CDN 节点，白白增加 `160ms+` RTT。
- **IPv6 路由劣化或黑洞**：目标域名同时返回 `A` 和 `AAAA` 记录，若代理宿主机 IPv6 出口绕路或不通，默认双栈拨号会先尝试 IPv6 并在超时后回退 IPv4，表现为固定的整秒级延迟。可在 `[egress.dns.resolver]` 中显式配置 `strategy = "prefer_ipv4"` 或 `"ipv4_only"`，并开启内存 TTL 缓存将 `dns_resolve` 压至 `< 0.1ms`。

### 第三步：在代理宿主机上绑定真实出口做路由与 ASN 排查

**关键注意事项**：如果 Ferry 配置了 `[egress.escapers.*]` 的 `bind_ip` 或 `interface`（多出口 IP / 多线 BGP / 家宽或专线出口池），在宿主机上做排查时**必须显式绑定相同的源 IP 或网卡**，否则系统默认走主网卡路由表，测出来的结果与业务真实出口毫无关系！

```bash
# 1) 绑定业务出口 IP，用 TCP 443 探测到目的 IP 的逐跳路由、ASN 与丢包
mtr -znrw -T -P 443 -a <bind_ip> -c 50 <dialed_dst_ip>

# 2) 绑定业务出口 IP，直接用 curl 复测分段耗时（剥离 Ferry 进程本身，做对照组）
curl --interface <bind_ip> -o /dev/null -s \
  -w 'dns=%{time_namelookup}s tcp=%{time_connect}s tls=%{time_appconnect}s ttfb=%{time_starttransfer}s total=%{time_total}s\n' \
  https://<target_domain>/

# 3) 核对宿主机本地策略路由（多网卡/多 IP 场景必查）
ip route get <dialed_dst_ip> from <bind_ip>
```

### 第四步：多出口 IP / 多 ASN 线路横向对比

当怀疑某条出口线路劣化（例如某云厂商公网出口晚高峰丢包，或某个出口 ASN 到目标 CDN 绕路），在同一台或同机房节点上对**不同出口 IP / Escaper** 做 A/B 对照测试：

```bash
# 对比出口 A（例如普通公网 ASN）与出口 B（例如优化 BGP / 专线 ASN）到同一目的 IP 的延迟与丢包
mtr -znrw -T -P 443 -a <egress_ip_A> -c 30 <dialed_dst_ip>
mtr -znrw -T -P 443 -a <egress_ip_B> -c 30 <dialed_dst_ip>
```

- **只有出口 A 慢、出口 B 正常**：确认是出口 A 所在运营商/ASN 线路问题，可通过修改 Ferry Egress 策略将高敏域名（如大模型 API、支付网关）切流至出口 B（参见 [23-deployment-topology-and-traffic-scheduling-design.md](23-deployment-topology-and-traffic-scheduling-design.md)）。
- **所有不同 ASN 出口都慢，且 `mtr` 丢包/高延迟都集中在最后 1~2 跳（目标 ASN 内部）**：确认是目的端自身接入网拥塞或目标源站故障。

---

## 6. 常见网络延迟根因速查矩阵

| 现象 / 指标特征 | 所属域 | 常见根因 | 核验方法与处置建议 |
| :--- | :---: | :--- | :--- |
| RTT 远超两地物理光速估算（如近邻跨境 `> 150ms`） | 双域 | **BGP 绕路（Detour）**，如亚洲互访绕经美国 | `mtr -zn` 查看 RTT 阶跃跳的 ASN 与反解机场码；更换就近出口 ASN 或切走优化专线/`ProxyChain` |
| 客户端 `mtr` 看起来很正常，但业务真实 RTT 很高 | Ingress | **非对称路由（回程绕路/拥塞）** | 在 Ferry 入口服务器上反向 `mtr -zn <client_ip>` 核对回程 ASN 与延迟 |
| `mtr` 从某两 ASN 交界跳起持续丢包 `> 1%` 且终点同样丢包 | 双域 | **运营商互联口（Peering/Transit）晚高峰拥塞** | 记录时间窗与双向 `mtr` 报告向机房/云厂商报障，临时切流至备用出口/边缘节点 |
| 延迟呈 `1000ms` / `3000ms` 整秒阶跃 | 双域 | **TCP SYN 重传** 或 **IPv6 黑洞回退** 或 **DNS 首台不可达超时** | 用 `X-Ferry-Trace: 4` 区分是 `dns_resolve` 还是 `escaper_dial`；检查 `ss -ti` 重传数与 IPv4 优先策略 |
| TCP 握手快，但 TLS 握手极慢或超时 | 双域 | **PMTU 黑洞**（大包分片被静默丢弃）或共享超大证书 | 核对隧道/VPC MTU，启用 TCP MSS Clamping，并参考 [TLS 大体积证书排查](runbook-tls-large-certificate.md) |
| 明文/反代接口 `escaper_dial` / `upstream_connect` 每次都非 0 | 双域 | **未复用上游连接池**（`conn=new`）导致每次请求都做完整 TCP/TLS 握手 | 用 `X-Ferry-Trace: 2` 检查 `conn=reused\|new`，核对上游 `Keep-Alive` 超时与连接池配置 |
| 代理节点访问 CDN 域名总是解析到跨洲 IP | Egress | 代理机上游 DNS 位置与机房不匹配，或缺少 ECS 透传 | 更换与代理机房同地域的递归 DNS，或在 `[egress.dns.resolver]` 配置就近解析器并开启 TTL 缓存 |
| 高延迟高丢包公网下，单连接吞吐上不去、尾延迟差 | 双域 | 宿主机仍使用传统 `cubic` 拥塞控制，丢包即大幅降窗 | 在 Linux 宿主机启用 **TCP BBR**（`net.ipv4.tcp_congestion_control = bbr`） |

---

## 7. 向运营商 / 云厂商提工单的标准取证清单

当排查确认问题出在底层公网/专线路由而非业务或网关配置时，收集以下 5 项证据可直接推进运营商定位，避免反复拉扯：

1. **精确时间窗（含时区）**：例如 `2026-12-22 20:30 ~ 21:00 UTC+8`（区分是否仅在晚高峰复现）；
2. **源与目的五元组上下文**：源 IP + 源 ASN、目的 IP + 目的 ASN、协议与端口（如 TCP 443）；
3. **双向 `mtr` 报告**：去程 `mtr -znrw -T -P 443 -c 100` 与回程 `mtr -znrw -c 100` 完整输出（不要截断中间跳）；
4. **应用层对照证据**：带有 `X-Ferry-Trace: 4` 的 `Server-Timing` / `X-Ferry-Diag-Net` 脱敏样本与 `curl -w` 分段耗时；
5. **对照组数据**（如有）：同机房另一条正常出口 IP 或正常目标 IP 的对比结果，证明本机资源与配置无异常。
