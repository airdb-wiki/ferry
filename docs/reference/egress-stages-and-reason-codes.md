# Egress 出站域任务阶段与状态码参考手册

本手册仅收录 **Egress 出站域**（`ferry-egress` + `ferry-escaper`，架构定位对标正向出口代理 `g3proxy`）在黑匣子（`FlightRecorder`）、实时抓包（`ferry-ctl tap --direction egress`）、在途连接表（`ConnRegistry`）及诊断响应头中的状态码、三条转发路径阶段演进与排查模型。

> 若排查的是外部客户端访问网关背后的业务站点（`ING_*`），请改查 **[Ingress 入站域任务阶段与状态码参考手册](ingress-stages-and-reason-codes.md)**。

---

## 出站观测字段概览

每条被记录的出站请求或隧道在 `RequestTrace`（`crates/ferry-trace/src/recorder.rs`）中携带专属的 `domain_detail`（`kind = "egress"`）：

- `policy` / `escaper` / `escaper_kind`：命中的出站策略名、逃逸器名称与类型（`"direct"` / `"proxy_chain"` / `"deny"`）；
- `dst_host` / `dst_port`：解析出的目标主机与端口；
- `dns_resolved_ips` / `ssrf_checked` / `ssrf_blocked_ip`：DNS 实际解析出的全部 IP 列表、是否执行了反 SSRF 检查以及触发拦截的具体私网/元数据 IP；
- `dialed_addr`：实际拨号的对端地址（`Direct` 模式下为校验通过的目标 `IP:Port`，`ProxyChain` 模式下为 `chain->host:port`）；
- `tunnel_mode` / `mitm_decrypted` / `close_reason`：是否为 `CONNECT` 隧道、是否经 Selective MITM 解密审查，以及隧道关闭原因；
- `parent_proxy_status` / `parent_server_timing`：多级 `ProxyChain` 级联时，下一跳父级代理回传的诊断信息。

在 `X-Ferry-Trace: 2` 的 `x-ferry-diag` 响应头中，`conn=` 字段直观反映连接形态：`reused` / `new`（明文 HTTP 连接池）、`tunnel`（默认零解密密文隧道）、`tunnel(bypass_pinned)`（命中 Apple 等证书固定硬豁免护栏直通）、`mitm_tunnel`（外层 MITM `CONNECT` 握手）、`mitm_new` / `mitm_reused`（内层解密后的加密回源连接新建或复用）。

---

## 一、出站任务结束原因：`EGR_*` 状态码与隧道 `close_reason`

源码定义于 `crates/ferry-egress/src/{server.rs,mitm.rs}`、`crates/ferry-escaper/src/{escaper.rs,ssrf.rs}` 与 `crates/ferry-trace/src/headers.rs`。

### 1. 正常结束与隧道生命周期控制

| 状态值 (`reason_code` / `close_reason`) | 载体 | 对标 `g3proxy` 状态 | 含义说明与常见场景 |
| --- | --- | --- | --- |
| `OK` | `reason_code` | `Finished` | 明文 HTTP 转发、`HTTP CONNECT` 隧道或 Selective MITM 内层 HTTPS 请求正常完成。 |
| `eof_clean` | 隧道 `close_reason` | `Finished` / `ClosedByClient` / `ClosedByUpstream` | `CONNECT` 双向密文隧道正常收发完数据并通过 TCP `FIN` 关闭。 |
| `eof_before_tls` | MITM `close_reason` | `ClosedEarlyByClient` | 客户端收到 `200 Connection Established` 后未发任何字节即主动断开。 |
| `mitm_bypass_pinned_sni(<sni>):<reason>` | MITM `close_reason` | `Finished`（豁免直通） | 裸 IP `CONNECT` 隧道首包 `ClientHello` 的 `SNI` 命中 `bypass_domains`（如 `*.icloud.com`），护栏 2b 触发无损切回 L4 原始证书直通。 |
| `mitm_fallback_non_tls:<reason>` | MITM `close_reason` | `Finished`（非 TLS 直通） | 命中 MITM 域名的隧道首字节非 `0x16`（非 TLS 流量），护栏 3 触发无损回退 L4 透明中继。 |
| `killed:idle_timeout` | 隧道 `close_reason` | `Idle` | 隧道在 `idle_timeout_secs` 周期内无双向数据收发（软水位 > 85% 时减半），被 `IdleReaper` 清理。 |
| `killed:max_lifetime` | 隧道 `close_reason` | `Idle`（存活上限） | 隧道超过 `max_lifetime_secs` 上限触发轮转回收。 |
| `killed:admin_kill` | 隧道 `close_reason` | `CanceledAsUserBlocked` | 管理员通过 `ferry-ctl conn kill` 按连接 ID、客户端 IP 或目标域名强杀在途隧道。 |
| `killed:security_lockdown` | 隧道 `close_reason` | `CanceledAsUserBlocked` | 节点进入 `Lockdown` 态势强制中断存量出站隧道。 |
| `killed:drain_timeout` | 隧道 `close_reason` | `CanceledAsServerQuit` | 节点优雅摘流超时退出时清理未结束隧道。 |

### 2. 目标源站（Upstream）与下一跳父代理（Escaper / Peer）异常

| 状态值 (`reason_code`) | 默认 HTTP 状态码 | RFC 9209 `error` | 对标 `g3proxy` 状态 | 含义说明与排查方向 |
| --- | --- | --- | --- | --- |
| `EGR_DNS_FAILED` | `502` | `dns_error` | `UpstreamNotResolved` | `Direct` 出口解析目标域名失败（`NXDOMAIN`、DNS 超时或无可用地址记录）。`reason_detail` 会附带实际使用的 DNS 服务器；据此核对 `[egress.dns.*]` 或出口节点 `/etc/resolv.conf` 与 DNS 连通性。 |
| `EGR_DIAL_CONNECT_ERR` | `502` | `connection_refused` | `UpstreamNotConnected` | 无法与目标 IP（或 `ProxyChain` 父代理地址）建立 TCP 连接（端口拒绝 `RST`、路由不可达，或 `bind_ip` 与目标 IPv4/IPv6 地址族不一致）。 |
| `EGR_DIAL_TIMEOUT` | `504` | `connection_timeout` | `ConnectTimeout` / `UpstreamAppTimeout` | `Escaper` 拨号超出 `connect_timeout_secs` 阈值（查看 `reason_detail` 区分是 `egress direct connect timeout` 还是 `proxy_chain connect timeout`）。 |
| `EGR_CHAIN_PARENT_REJECT` | 父代理状态码 / `502` | `http_response_error` | `UpstreamNotNegotiated` | `ProxyChain` 模式下，到父级代理的 TCP 已连通，但父级代理拒绝了 `CONNECT`（例如父代理返回 `407` 账密不符或 `403` 策略拦截）。直接查看响应头 `Proxy-Status` 第一跳确定父节点拒绝原因。 |
| `EGR_UPSTREAM_PROTOCOL` | `502` | `http_response_error` | `InvalidUpstreamProtocol` | 明文 HTTP 或 Selective MITM 向远端服务器发送请求时协议握手失败、响应格式非法或对端提前重置连接。 |
| `EGR_MITM_ORIGIN_TLS_ERR` | `502` | `proxy_internal_error` | `UpstreamTlsHandshakeFailed` | Selective MITM 新建回源连接时，远端 HTTPS 服务器证书未通过操作系统根证书库（或 `upstream_ca_path`）校验。 |
| `EGR_MITM_TLS_TIMEOUT` | `504` | `proxy_internal_error` | `UpstreamTlsHandshakeTimeout` | Selective MITM 双端 TLS 握手超出 `[egress.mitm] handshake_timeout_secs`。 |
| `EGR_MITM_CERT_AGENT_UNREACHABLE` | `502` | `proxy_internal_error` | — | 无法连接 `ferry-fcgen`：进程未启动、UDS 权限不足，或 mTLS 握手失败。 |
| `EGR_MITM_CERT_AGENT_TIMEOUT` | `502` | `proxy_internal_error` | — | 签发请求超出 `[egress.mitm.cert_agent] timeout_ms`。 |
| `EGR_MITM_CERT_DENIED` | `502` | `proxy_internal_error` | — | 域名被 `ferry-fcgen` 拒签：命中 `deny_domains` / Apple 护栏、泛域名或格式非法。应改为加入 `bypass_domains` 直通。 |
| `EGR_MITM_CERT_GEN_FAILED` | `502` | `proxy_internal_error` | — | 签发过程内部失败，或 `ferry-fcgen` 工作队列已满。结合 `ferry-fcgen` 审计日志排查。 |

> `EGR_MITM_CERT_*` 发生在客户端已收到 `200 Connection Established` 之后：客户端只会看到 TLS 连接中断，表中 `502` 仅记录在黑匣子里。配置 `on_error = "passthrough"` 时不产生这些状态码，而是退回密文直通并打上 `mitm:cert_err_passthrough` 标签。

### 3. 客户端接入、代理鉴权与协议异常

| 状态值 (`reason_code`) | 默认 HTTP 状态码 | RFC 9209 `error` | 对标 `g3proxy` 状态 | 含义说明与排查方向 |
| --- | --- | --- | --- | --- |
| `EGR_AUTH_407` | `407` | `proxy_authentication_required` | `ClientAuthFailed` | 出站监听器开启 `require_auth = true`，但客户端未传 `Proxy-Authorization: Basic ...` 或账密错误。 |
| `EGR_BAD_TARGET` | `400` | `http_request_error` | `InvalidClientProtocol` | 无法从请求 URI 或 `Host` 头解析出合法目标 `host:port`（如未以 `-x` 代理方式调用，或 IPv6 字面量漏写方括号 `[...]`）。 |

### 4. 出网策略、反 SSRF、AI Prompt DLP 与 MITM 拦截异常

| 子类 | 状态值 (`reason_code`) | 默认 HTTP 状态码 | RFC 9209 `error` | 触发条件与排查工具 |
| --- | --- | --- | --- | --- |
| 域名与端口策略 | `EGR_POLICY_DENY_DOMAIN` | `403` | `access_denied` | 目标域名命中策略 `deny_domains` 黑名单（黑名单优先于 `allow_domains`）。 |
| 域名与端口策略 | `EGR_POLICY_NO_MATCH` | `403` | `access_denied` | 目标域名、端口、国家、用户组或 Condition DSL 未命中任何允许策略。调用 `POST /api/egress/simulate` 查看每条策略的跳过原因。 |
| 域名与端口策略 | `EGR_ESCAPER_DENY` | `403` | `access_denied` | 命中的出站策略指向了 `type = "deny"` 的阻断型 Escaper。 |
| 反 SSRF 防护 | `EGR_SSRF_PRIVATE_IP` | `403` | `destination_ip_prohibited` | 策略开启 `block_private_ips = true` 时，目标字面量或 DNS 解析出的任一 IP 属于环回（`127/8`、`::1`）、私网（`10/8`、`172.16/12`、`192.168/16`、`fc00::/7`）、CGNAT 或云元数据（`169.254.169.254`）。黑匣子 `ssrf_blocked_ip` 字段直接给出被拦 IP。 |
| 插件与配额限制 | `EGR_IP_ACL_DENY` · `EGR_FP_BLOCKED` · `EGR_WAF_BLOCK` | `403` | `access_denied` | 出站客户端命中源 IP 黑名单、脚本伪装浏览器指纹拦截或出站 WAF 规则。 |
| 插件与配额限制 | `EGR_RATE_LIMITED` · `EGR_LLM_TPM_LIMITED` · `EGR_LLM_RPM_LIMITED` | `429` | `limit_exceeded` | 超出出站速率限制或大模型每分钟 Token/请求配额。 |
| 插件与配额限制 | `EGR_CONN_LIMIT_EXCEEDED` | `503` | `limit_exceeded` | 超出出站监听器或插件级并发连接数配额上限。 |
| 出境数据防泄漏 | `EGR_DLP_BLOCK` | `403` | `access_denied` | 明文 HTTP 或 Selective MITM 解密后的 HTTPS 请求中检出私钥、API Key、云凭据、银行卡或身份证号，且 DLP 为 `block` 模式（注：`mask` 模式下原位脱敏放行，状态为 `OK` 并注入响应头 `x-ferry-dlp: masked`）。 |
| 级联防环 | `EGR_PROXY_LOOP` | `508` | `proxy_loop_detected` | 多级 `ProxyChain` 级联时 `X-Ferry-Via` 检测到代理环路（如 `E1 → E2 → E1`）或超出 `trace.max_hops`。 |
| MITM 拦截握手 | `EGR_MITM_TLS_ERR` | `502` | `proxy_internal_error` | 对标 `g3proxy` `InterceptionError`：Selective MITM 隧道建立后双端 TLS 握手失败。查看 `reason_detail`：`client_tls_accept_failed` 表示客户端未信任 Ferry `LocalRootCa`（或属于证书固定应用，应加入 `[egress.mitm] bypass_domains`）；`origin_tls_verify_failed` 表示远端源站证书未通过校验。 |

### 5. 插件与内部异常

| 状态值 (`reason_code`) | 默认 HTTP 状态码 | RFC 9209 `error` | 含义说明 |
| --- | --- | --- | --- |
| `EGR_PLUGIN_ERR` · `EGR_PLUGIN_BLOCK` | `500` / 插件状态码 | `proxy_internal_error` | 出站插件执行报错或未归类插件短路拦截。 |

---

## 二、出站三条流量路径的阶段演进与 `StageSpan` 对照

对标 `g3proxy` 的 8 阶段模型（`Created` → `Preparing` → `LoggedIn` → `Connecting` → `Connected` → `Replying` → `Relaying` → `Finished`），Egress 按流量形态呈现三条清晰的阶段链（注：写入 HTTP `Server-Timing` 响应头时，`plugin:<name>` 中的 `:` 会按规范转为下划线 `plugin_<name>`）：

| 生命周期阶段 | 路径 A：明文 HTTP 正向代理 | 路径 B：默认零解密 `CONNECT` 隧道 | 路径 C：Selective MITM HTTPS DLP |
| --- | --- | --- | --- |
| **1. `Created`** | 连接准入 + `parse_target` | 连接准入 + `parse_target` | 外层：`parse_target`<br/>内层：`mitm_http_parse` |
| **2. `LoggedIn`** | `proxy_auth`（开启认证时） | `proxy_auth`（开启认证时） | 外层校验后内层自动继承 `auth_user` |
| **3. `Preparing`** | `policy_match` → `plugin:<name>` → `plugin_body:<name>`（DLP/配额） | `policy_match` → `plugin:<name>` | 外层：`policy_match`<br/>内层：`plugin:<name>` → `plugin_body:<name>`（Prompt DLP 脱敏/阻断） |
| **4. `Connecting`** | `dns_resolve` → `anti_ssrf` → `escaper_dial`（支持连接池 `reused=true`） | `dns_resolve` → `anti_ssrf` → `escaper_dial` | 外层：`dns_resolve` → `anti_ssrf` → `escaper_dial` → `mitm_tls_handshake`<br/>内层新建：`escaper_dial` → `origin_tls_handshake` |
| **5. `Connected` & `Replying`** | 连接就绪，准备发送请求 | 向客户端回写 `HTTP/1.1 200 OK` | 外层回写 `200 OK` 并完成双端并行 TLS 验签（同时保留首包 `JA3`/`JA4`） |
| **6. `Relaying`** | `http_forward` | `tunnel_relay`（零解密转发 + 首包嗅探 `JA4`） | 标准响应：`https_forward`<br/>AI SSE 流式响应：`https_forward_stream`（零缓冲透传） |
| **7. `Finished`** | `total` + `ferry-audit` 出境落账 | `total` + 隧道关闭时记录双向总字节 | 每笔内层 HTTPS 请求独立记录 `total` 与 DLP 审计链 |

---

## 三、出站 `stage + reason` 联合排查实战

1. **`stages[]` 停在 `policy_match` / `anti_ssrf` / `plugin_body:*`（无 `escaper_dial`）+ `403`**
   - **结论**：Ferry 未向外部网络发出任何数据包，100% 为本地策略拒绝。
   - 若为 `EGR_SSRF_PRIVATE_IP`，看黑匣子 `dns_resolved_ips` 与 `ssrf_blocked_ip` 核对域名是否被内网 Split-DNS 解析到了私有地址；若为 `EGR_DLP_BLOCK`，说明请求体夹带了高敏凭据被本地阻断。
2. **`stages[]` 停在 `escaper_dial` + `EGR_CHAIN_PARENT_REJECT` vs `EGR_DIAL_CONNECT_ERR`**
   - **隔离本跳与父代理**：`EGR_DIAL_CONNECT_ERR`（报错含 `parent proxy connect failed`）代表本节点连不上父代理端口；而 `EGR_CHAIN_PARENT_REJECT` 代表本节点与父代理通信正常，是**父代理**拒绝了该目标（查看多跳 `Proxy-Status` 首项即可定位父代理上的具体 `EGR_*` 原因码）。
3. **Selective MITM 报 `EGR_MITM_TLS_ERR`（`mitm_tls_handshake` 阶段报错）**
   - 看 `reason_detail` 前缀一秒区分责任方：
     - `client_tls_accept_failed`：**本地客户端**未信任 Ferry 根证书（执行 `ferry-ctl cert export-ca` 导入信任），或该客户端启用了证书固定（应将该域名加入 `[egress.mitm] bypass_domains`）；
     - `origin_tls_verify_failed`：**远端服务器**证书无效或由企业私有 CA 签发（需配置 `upstream_ca_path`）。
4. **`CONNECT 200` 成功进入 `tunnel_relay`，但中途断流**
   - 查看隧道关闭后写入黑匣子的 `close_reason` 与双向字节数：`killed:idle_timeout` 表示双方静默超时被正常清理；若 `bytes_in > 0`、`bytes_out == 0` 且瞬间出现 `io_error:connection reset`，多为出口上游链路对目标 `SNI` 进行了连接重置。

---

## 四、出站排障常用命令

```bash
# 1. 免外网流量仿真目标域名的策略命中、反 SSRF 与 Selective MITM 动作 (mitm_action)
curl -s -X POST http://127.0.0.1:9090/api/egress/simulate \
  -H 'Content-Type: application/json' \
  -d '{"dst_host":"api.openai.com","dst_port":443}' | jq

# 2. 携带分级诊断头测试明文或 Selective MITM 出站请求
curl -i -x http://127.0.0.1:3128 http://ifconfig.io -H "X-Ferry-Trace: 3"
curl -i --proxy-header "X-Ferry-Trace: 2" -x http://127.0.0.1:3128 https://ifconfig.io

# 3. 仅检索出站域黑匣子记录、原因码排行与在途 CONNECT 隧道（含实时 JA4 与字节数）
curl -s 'http://127.0.0.1:9090/api/traces?direction=egress&limit=20' | jq
curl -s 'http://127.0.0.1:9090/api/traces/summary' | jq '[.reasons[] | select(.direction=="egress")]'
ferry-ctl conn ls --protocol egress_connect
```

相关文档：[出站代理入门实操](../guides/egress-proxy.md) · [Egress 配置参考](egress-config.md) · [Egress 排障手册](../runbook-egress-troubleshooting.md) · [`Server-Timing` 耗时拆账指南](../runbook-trace-and-timing-analysis.md)。
