# Egress 链路排障手册（Runbook）

> **适用范围**：`ferry-egress`（HTTP `CONNECT` 加密隧道 / Plain HTTP 正向代理 / Selective MITM + AI Prompt DLP / Proxy-Auth / 多维出网策略）与 `ferry-escaper`（`Direct` + `bind_ip` / `ProxyChain` 多跳级联 / `Deny` / DNS 解析与 Anti-SSRF）及 `ferry-audit`（出站流量与字节统计），覆盖单跳与多层 Egress 级联场景。
> **Egress 专属参考手册**：[Egress 状态码与阶段手册 (`EGR_*`)](reference/egress-stages-and-reason-codes.md) · [Egress 配置参考](reference/egress-config.md) · [出站代理入门实操](guides/egress-proxy.md)

---

## 1. 30 秒黄金分诊清单（先看这 4 步再猜原因）

Egress 排障最忌直接猜“是不是防火墙挡了”。按以下 4 步快速定责：

```bash
# 1) 查看 Egress 监听、策略、Escaper 配置概况
curl -s http://127.0.0.1:9090/api/egress | jq

# 2) 查看 Egress 实时请求量、Anti-SSRF 拦截计数与最近失败事件
curl -s http://127.0.0.1:9090/api/metrics/realtime | jq '{egress_requests, egress_ssrf_blocked, recent_egress_events: [.recent_events[] | select(.direction=="egress")][0:5]}'

# 3) 零侵入策略模拟（无需发真实外网流量，直接看策略跳过原因与 Anti-SSRF 判定）
curl -s -X POST http://127.0.0.1:9090/api/egress/simulate \
  -H 'Content-Type: application/json' \
  -d '{"dst_host":"ifconfig.io","dst_port":443,"client_ip":"10.0.1.5","country":"CN","auth_user":"alice","groups":["engineering"]}' | jq

# 4) 最小化复现（用 -v 同时看 CONNECT 握手响应码与 Proxy-Status）
curl -v -x http://127.0.0.1:3128 http://ifconfig.io
curl -v -x http://127.0.0.1:3128 https://ifconfig.io
# IPv6 字面量目标注意加方括号并加单引号防 shell 展开：
curl -v -g -x http://127.0.0.1:3128 'http://[2606:4700:4700::1111]/'
```

> [!TIP]
> 也可以直接打开内嵌 Dashboard **`http://<node>:9090/egress`**，使用右侧 **Egress Policy & Anti-SSRF Simulator** 一键测试任意域名、IPv4、IPv6 或 `169.254.169.254` 云元数据 SSRF。

### 1.1 快速区分两种出站代理模式：HTTP Forward vs TCP `CONNECT` 隧道

同一条 `:3128` Egress 监听端口同时承载两种截然不同的转发模式，排障和加染色头前先确认走的是哪一种：

| 对比维度 | **HTTP Forward（明文 HTTP 正向转发）** | **TCP `CONNECT` 隧道（HTTPS / 任意 TCP 透传）** |
| :--- | :--- | :--- |
| **触发场景** | 访问明文 `http://...` 目标 | 访问 `https://...` 或任意非明文 TCP 协议（未触发 MITM 时为纯四层密文直通） |
| **`curl -v` 首行请求（`>`）** | `GET http://aid.run/json HTTP/1.1`（业务方法 + 完整 Absolute-URI） | `CONNECT aid.run:443 HTTP/1.1`（固定 `CONNECT` + `host:port`） |
| **X-Ray 染色头传法** | 直接传 `-H "X-Ferry-Trace: 2"` | 必须传 **`--proxy-header "X-Ferry-Trace: 2"`**（`-H` 会进 TLS 密文发给源站，代理看不到） |
| **`X-Ferry-Diag` 的 `conn=`** | `conn=new` / `conn=reused`（支持上游 Keep-Alive 连接池复用；DNS 阶段失败为 `conn=none`） | **`conn=tunnel`**（逐连接建立端到端四层隧道） |
| **`Server-Timing` 末尾阶段** | 包含 **`http_forward`**（含上游 HTTP 响应耗时） | 到 **`escaper_dial`** 即结束（不含隧道内端到端 TLS 握手与业务数据耗时） |
| **代理能否看到 L7 内容** | 能（可直接执行明文 L7 插件、DLP 与请求头审计） | 默认不能（仅见 SNI/IP/端口与字节数；仅当显式命中 `[egress.mitm]` `mitm_domains` 时才解密） |

```bash
# 验证 HTTP Forward（观察 > GET http://...、conn=new|reused 与 http_forward 阶段）
curl -x http://127.0.0.1:3128 -H "X-Ferry-Trace: 2" http://aid.run/json -v

# 验证 TCP CONNECT 隧道（观察 > CONNECT aid.run:443、conn=tunnel 与 escaper_dial 阶段）
curl -x http://127.0.0.1:3128 --proxy-header "X-Ferry-Trace: 2" https://aid.run/json -v
```

---

## 2. 按响应码 / 现象速查排障矩阵

### 2.1 返回 `407 Proxy Authentication Required`（`EGR_AUTH_407`）

- **根因**：`[egress.listeners.*]` 开启了 `require_auth = true`，但客户端未传 `Proxy-Authorization: Basic ...` 或账密不匹配。
- **排查**：
  1. 复现时带凭据测试：`curl -v -x http://user:pass@127.0.0.1:3128 https://ifconfig.io`；
  2. 若配置使用了 `env://...` 或 `file://...` 密钥引用，确认进程环境变量或密钥文件无多余尾随空格/权限问题。

---

### 2.2 返回 `403 Forbidden`（最高频！4 种截然不同的根因）

`403` 必须通过响应正文 / `Proxy-Status` / `/api/egress/simulate` 精确区分以下 4 类：

| 子类 (`reason_code`) | 典型报错特征 | 排查与处置 |
| :--- | :--- | :--- |
| **① 命中黑名单** (`EGR_POLICY_DENY_DOMAIN`) | `target host '...' denied by egress policy '...'` | 检查该策略及更高优先级策略的 `deny_domains`（`deny_domains` 始终先于 `allow_domains` 评估） |
| **② 未命中任何允许策略** (`EGR_POLICY_NO_MATCH`) | `egress target 'host:port' is not allowed by any policy` | 调用 `POST /api/egress/simulate` 查看 `trace[]`：<br/>- `domain_not_in_allowlist`：将域名加入 `allow_domains`（`*.foo.com` 同时匹配根域与子域；设为 `["*"]` 或省略则放通任意 IPv4/IPv6/域名）<br/>- `port_not_allowed`：检查 `allow_ports`（设为空 `[]` 则不限端口）<br/>- `country_mismatch` / `user_mismatch` / `group_mismatch` / `condition_false`：核对客户端 IP 的 Geo 映射、`user_groups` 及 Condition DSL |
| **③ 触发反 SSRF 保护** (`EGR_SSRF_PRIVATE_IP`) | `anti-SSRF blocked private/metadata target IP ...` 或 `blocked resolved private/metadata IP ...` | **最容易踩坑**：即使目标写的是合法域名，只要其 DNS 解析结果包含环回（`127/8`、`::1`）、私网（`10/8`、`172.16/12`、`192.168/16`、`fc00::/7`）、CGNAT（`100.64/10`）或云元数据（`169.254.169.254`），都会被硬阻断并递增 `ferry_egress_ssrf_blocked_total`。<br/>**安全确认**：先确认不是内网 SSRF 攻击或内网 Split-DNS 误指；仅在明确需要代理内网服务时，对指定内部策略单独设置 `block_private_ips = false` |
| **④ 显式拒绝 Escaper** (`EGR_ESCAPER_DENY`) | 命中的策略指向了 `type = "deny"` 的 Escaper | 调整策略优先级或更换为 `direct` / `proxy_chain` Escaper |

---

### 2.3 返回 `400 Bad Request`（`EGR_BAD_TARGET`）

- **根因**：无法从请求 URI 或 `Host` 头解析出合法的 `host:port`。
- **排查**：
  1. 若直接向代理端口发了相对路径请求（如 `curl http://127.0.0.1:3128/test` 而非 `-x` 代理模式）且缺少有效 `Host` 头，会报 400；
  2. 访问 IPv6 地址必须带标准方括号（如 `http://[2606:4700:4700::1111]:80/` 或 `CONNECT [2606:4700:4700::1111]:443`）。

---

### 2.4 返回 `502 Bad Gateway` / `504 Gateway Timeout`（出网建连失败）

按 `Direct` 与 `ProxyChain` 两种 Escaper 分类定位：

1. **DNS 解析失败（`EGR_DNS_FAILED` / `502`）**：
   - 报错包含 `DNS resolution failed` 或 `DNS returned no addresses`。
   - 检查代理节点/容器内 `/etc/resolv.conf`、上游 DNS 可达性，以及目标是否只有 IPv6 AAAA 记录但宿主机无 IPv6 路由。
2. **`Direct` 出口直连失败或超时（`EGR_DIAL_CONNECT_ERR` / `EGR_DIAL_TIMEOUT`）**：
   - 核对出口安全组/防火墙是否放通目标端口；
   - 若配置了多 IP 出口池 `bind_ip`，确认该 IP 确实绑定在当前宿主机网卡上，且 IPv4/IPv6 地址族与目标匹配（不能用 IPv4 `bind_ip` 去连 IPv6 目标）。
3. **`ProxyChain` 父级代理拒绝或超时（`EGR_CHAIN_PARENT_REJECT` / `EGR_DIAL_TIMEOUT`）**：
   - 报错包含 `parent proxy connect failed` → 本节点到 `proxy_addr` 网络不通或端口未监听；
   - 报错包含 `parent proxy rejected CONNECT with HTTP 407/403` → 检查 `ProxyChain` 的 `username`/`password` 凭据，或检查父级代理的策略白名单。

---

### 2.5 `CONNECT 200` 建连成功，但传输中断 / 疑似异常外泄

1. **长连接或 AI/大模型流式请求中途断连**：
   - 核对 `[egress.listeners.*]` 的 `idle_timeout_secs`（默认 30s，长耗时流式响应如 AI 推理可适当调大至 `120`~`300`）；
   - 多跳场景下对比 E1 与 E2 黑匣子中的断开原因 `close_reason`（如 `eof_clean`、`killed:idle_timeout`、`killed:max_lifetime` 或 `io_error:...`），迅速判断是哪一跳触发了空闲回收或连接重置。
2. **排查失陷主机数据外泄 / C2 异常外联（安全/护网实战）**：
   ```bash
   # 查看按目标域名、出口通道、用户、国家聚合的出站次数与上行/下行字节数（重点盯 bytes_in/bytes_out 突增）
   curl -s http://127.0.0.1:9090/api/audit/stats | jq '{egress_departures, egress_bytes_in, egress_bytes_out, egress_by_target, egress_by_user, egress_by_country}'

   # 查看最近带 WORM 哈希链的出站审计明细分录
   curl -s http://127.0.0.1:9090/api/audit/recent | jq '[.[] | select(.stage=="egress_departure")][0:10]'
   ```

---

### 2.6 Selective MITM 按域名 HTTPS 解密与 AI Prompt DLP 排障

当开启 `[egress.mitm] enabled = true` 时（参见 [19-workstation-egress-socks5-process-and-mitm-dlp.md](19-workstation-egress-socks5-process-and-mitm-dlp.md)），按以下步骤分诊：

1. **先用仿真器免流量确认目标域名的 MITM 裁决（`mitm_action`）**：
   ```bash
   curl -s -X POST http://127.0.0.1:9090/api/egress/simulate \
     -H 'Content-Type: application/json' \
     -d '{"dst_host":"api.openai.com","dst_port":443}' | jq '{allowed, policy, mitm_action, plugins}'
   ```
   - `"decrypt_dlp"`：命中 `mitm_domains`，将执行动态证书解密并过一遍 `DlpPlugin` / `[audit.dlp]`；
   - `"bypass_pinned"`：命中 `bypass_domains`（含内置 Apple `*.apple.com` / `*.icloud.com` / `*.mzstatic.com` / `*.cdn-apple.com` 硬豁免护栏），强制走 L4 原始证书直通；
   - `"passthrough"`：未列入 `mitm_domains`（或策略设了 `mitm = false`），保持零解密直通。

2. **客户端报错 `SSL certificate problem: unable to get local issuer certificate`（黑匣子记 `EGR_MITM_TLS_ERR` -> `client_tls_accept_failed`）**：
   - **根因**：目标域名命中了 `mitm_domains`，但本机或对应语言运行时尚未信任 Ferry 的 `LocalRootCa`（建议配置 `[tls] storage_dir` 持久化根证书，避免重启更换 CA）。
   - **处置**：
     ```bash
     # 导出当前生效的 Local Root CA
     ferry-ctl cert export-ca -o ferry-local-ca.crt

     # macOS 系统钥匙串全局信任（Safari / Chrome / curl / 原生 App）
     sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ferry-local-ca.crt

     # Python (requests/httpx/openai) 或 Node.js 独立 CA 信任库
     export SSL_CERT_FILE="$PWD/ferry-local-ca.crt"
     export NODE_EXTRA_CA_CERTS="$PWD/ferry-local-ca.crt"
     ```
   - 若某第三方客户端内置了严格的 Certificate Pinning（无法信任自建根证书），将其域名加入 `[egress.mitm] bypass_domains = ["*.vendor.com"]` 即可热重载立即豁免直通。

3. **黑匣子或响应报错 `502 EGR_MITM_TLS_ERR (origin_tls_verify_failed)` / `EGR_MITM_ORIGIN_TLS_ERR`**：
   - **根因**：Ferry 向远端真实 HTTPS 源站握手时，源站证书校验失败（证书过期、域名不匹配，或企业内网私有源站使用了内部私有 CA）。
   - **处置**：绝不建议在公网开启 `upstream_insecure_skip_verify`；若目标为企业内部私有 CA 签发的模型网关，配置 `[egress.mitm] upstream_ca_path = "/etc/ferry/corp-ca.crt"`。

4. **AI 对话返回 `403 Forbidden`（`EGR_DLP_BLOCK`）或确认是否触发了原位自动脱敏（`x-ferry-dlp: masked`）**：
   - 当 DLP 插件配置为 `mode = "block"`（或处于 `Wartime` / `Lockdown` 战时态势自动提级）时，夹带 `sk-...`、`AKIA...`、SSH/PEM 私钥等敏感信息的请求会被直接 `403` 阻断，上游 0 字节触达；
   - 日常开发机推荐设为 `mode = "mask"`：Ferry 原位替换为 `[REDACTED:...]` 后放行，并在响应头回写 `x-ferry-dlp: masked`；可通过 `curl -x http://127.0.0.1:3128 https://api.openai.com/... -H "X-Ferry-Trace: 3" -v` 直接在内层 HTTPS 响应中看到完整的 `Server-Timing`、`x-ferry-diag` (`conn=mitm_new|mitm_reused`) 与保留的真实客户端 `JA4` 指纹。

---

## 3. 多层 Egress（`ProxyChain` 多跳）级联排障与 `Proxy-Status` 解读

典型拓扑：`客户端 → proxy-1 (corp-bj) --[ProxyChain]--> proxy-2 (dmz-hk) --[ProxyChain]--> proxy-3 (exit-sg) → xxx.aid.run:443`

1. **HTTPS 代理 X-Ray 染色必须用 `--proxy-header`（切勿误用 `-H`）**：
   - 经代理访问 HTTPS 时，`-H "X-Ferry-Trace: 1"` 会被 `curl` 放进 TLS 密文隧道发给源站，Ferry 在 `CONNECT` 阶段看不到；必须改用 `--proxy-header`：
     ```bash
     curl -x http://127.0.0.1:3128 --proxy-header "X-Ferry-Trace: 1" https://aid.run/json -v
     ```
   - `curl -v` 输出的 `* CONNECT: no ALPN negotiated` **完全正常**：明文 HTTP 代理（`http://`）在客户端到代理之间无 TLS 握手，不协商 ALPN，隧道内到目标站的 TLS 1.3 / HTTP/2 ALPN 仍会正常协商（`* ALPN: server accepted h2`）。

2. **多跳 `Proxy-Status`（RFC 9209）定责顺序与长度保护**：
   - **Verbose（X-Ray 染色）模式**：按 RFC 9209 从左到右逗号串联——**最左边是离故障源最近的节点，最右边是离客户端最近的节点**。例如第 3 跳 `proxy-3` 发生 DNS 失败时：
     ```http
     Proxy-Status: proxy-3; error=dns_error; next-hop="xxx.aid.run:443"; details="EGR_DNS_FAILED: dns=127.0.0.11; Name does not resolve", proxy-2; next-hop="proxy-3:3128"; received-status=502, proxy-1; next-hop="proxy-2:3128"; received-status=502
     ```
     - 最左 `proxy-3` 带 `error=dns_error` 与紧凑 `details`（直接标明实际 DNS 服务器 `dns=...` 与精简原因）→ **根因在第 3 跳**；
     - `proxy-2`、`proxy-1` 仅追加 `received-status=502`，不重复冗余 `details`。
   - **头长度硬上限保护（`1024 Bytes`）**：单条 `details` 上限 160 字符并自动剥离与 `next-hop` 重复的前缀；若多跳总长度超过 **1024 字节**，自动折叠为 **`<最左故障源头跳>, ..., <最右当前跳>`**，既不丢根因也不撑爆代理/LB 响应头限制。
   - **Safe（默认不带 `X-Ferry-Trace`）模式**：最外层节点自动折叠整条多跳链，仅返回脱敏摘要 `ferry; error=http_response_error; details="EGR_CHAIN_PARENT_REJECT (<request_id>)"`，防止向公网泄露内部节点名与 DNS 地址。
   - 遇到 `508 Loop Detected`（`EGR_PROXY_LOOP`）：检查 `X-Ferry-Via` 是否出现环路配置。

3. **自定义出口 DNS（`[egress.dns.resolver]`）与网卡绑定（`[egress.escapers.interface]`）**：
   - 当容器默认 `/etc/resolv.conf`（如 Docker `127.0.0.11`）异常或不同出口需要独立 DNS 时，可按以下方式显式分离配置（Ingress 侧同样支持对称的 `[ingress.dns.resolver]`）：
     ```toml
     [egress.dns.resolver]
     servers = ["1.1.1.1:53", "8.8.8.8"]
     timeout_ms = 1500
     cache_ttl_secs = 60

     [egress.escapers.interface]
     name = "eth0"           # Linux 下通过 SO_BINDTODEVICE 绑定网卡，可选配 bind_ip
     resolver = "resolver"   # 省略时若定义了 [egress.dns.resolver] 也会自动生效
     ```

4. **`CONNECT 200` 之后的端到端 TLS 隧道**：
   - 隧道内为端到端密文，中间层不解密；排障依赖握手阶段共享的 **`trace_id` / `X-Request-Id`** 关联各跳的隧道生命周期统计（`tunnel_duration_ms`、`bytes_in/out`、`close_reason`）。
5. **跨节点一键拼装多跳瀑布树**（完整多级 `Proxy-Status` 三种形态解读与跨跳专线 RTT 减法拆账详见 [runbook-trace-and-timing-analysis.md 第 5 节](runbook-trace-and-timing-analysis.md)）：
   ```bash
   ferry-ctl trace <trace_id_or_request_id> \
     --admins http://corp-bj:9090,http://dmz-hk:9090
   ```

---

## 4. 应急止血与高频操作速查

```bash
# 1) 紧急封堵高危外联域名（红蓝对抗/发现 C2 回连）：
#    在对应 [egress.policies.*] 中将恶意域名加入 deny_domains，保存后 2s 内自动无损热重载生效

# 2) 配置修改后先做静态预检再重载
ferry -c /etc/ferry/ferry.toml --test

# 3) 验证 Egress Anti-SSRF 云元数据防护是否处于生效状态（预期 403 PASS）
ferry-ctl drill --egress-addr 127.0.0.1:3128 --ingress-addr 127.0.0.1:8080 --skip-honeypot
```
