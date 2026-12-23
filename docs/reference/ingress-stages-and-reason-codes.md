# Ingress 入站域任务阶段与状态码参考手册

本手册仅收录 **Ingress 入站域**（`ferry-ingress` + `ferry-upstream`，架构定位对标反向代理网关 `g3tiles`）在黑匣子（`FlightRecorder`）、实时抓包（`ferry-ctl tap --direction ingress`）、在途连接表（`ConnRegistry`）及诊断响应头中的状态码、阶段演进与排查模型。

> 若排查的是应用或工作站通过正向代理访问外部服务（`EGR_*`），请改查 **[Egress 出站域任务阶段与状态码参考手册](egress-stages-and-reason-codes.md)**。

---

## 入站观测字段概览

每条被记录的入站请求在 `RequestTrace`（`crates/ferry-trace/src/recorder.rs`）中携带专属的 `domain_detail`（`kind = "ingress"`）：

- `tenant` / `route` / `upstream` / `subcluster`：命中的多租户域、路由名、上游池与 GSLB 子集群；
- `buffering`：`"buffered"`（整包缓冲）或 `"streaming"`（AI SSE 零缓冲流式透传）；
- `cache_status`：`"MISS"` / `"HIT"` / `"STALE"` / `"BYPASS"`；
- `attempts[]`：每次上游尝试的目标实例地址、子集群、单次耗时与结果（自动揭示被重试或 `priority_failover` 掩盖的单实例故障）；
- `mirrored_to` / `fallback_used`：影子镜像目标与是否启用了路由静态降级响应。

---

## 一、入站任务结束原因：`ING_*` 状态码与长连接 `close_reason`

源码定义于 `crates/ferry-ingress/src/server.rs` 与 `crates/ferry-trace/src/headers.rs`。

### 1. 正常结束、路径规范化跳转与入站长连接生命周期控制

| 状态值 (`reason_code` / `close_reason`) | 载体 | 对标 `g3tiles` 状态 | 含义说明与常见场景 |
| --- | --- | --- | --- |
| `OK` | `reason_code` | `Finished` | 入站 HTTP 请求、缓存命中、内存直返或 WebSocket `101` 握手正常完成。 |
| `ING_SLASH_REDIRECT` | `reason_code` (`308`) | `Finished`（规范化跳转） | 监听器设置 `slash_mode = "redirect"` 时，对含连续斜杠的请求（如 `///ping?a=1`）返回 `308 Permanent Redirect` 跳转至折叠后的规范路径 `/ping?a=1`。 |
| `eof_clean` | WebSocket `close_reason` | `Finished` / `ClosedByClient` | WebSocket 双向隧道正常收发完毕并关闭。 |
| `killed:idle_timeout` | WebSocket / SSE | `Idle` | 连接在 `[connections] idle_timeout_secs` 周期内无数据交互被 `IdleReaper` 回收。 |
| `killed:max_lifetime` | WebSocket / SSE | `Idle`（存活上限） | 单条长连接超过 `max_lifetime_secs` 最大存活秒数触发轮转关闭。 |
| `killed:admin_kill` | WebSocket / SSE | `CanceledAsUserBlocked` | 管理员通过 `ferry-ctl conn kill` 主动踢除该在途连接。 |
| `killed:security_lockdown` | WebSocket / SSE | `CanceledAsUserBlocked` | 节点切换至 `Lockdown` 封锁态势并触发存量长连接清理。 |
| `killed:drain_timeout` | WebSocket / SSE | `CanceledAsServerQuit` | 节点进入 `Draining` 滚动下线且超出排空等待窗口。 |

### 2. 上游后端（Upstream）交互异常

| 状态值 (`reason_code`) | 默认 HTTP 状态码 | RFC 9209 `error` | 对标 `g3tiles` 状态 | 含义说明与排查方向 |
| --- | --- | --- | --- | --- |
| `ING_UPSTREAM_CONNECT_ERR` | `502` | `connection_refused` | `UpstreamNotConnected` / `UpstreamTlsHandshakeFailed` | 无法与后端实例建立 TCP 连接（端口未监听、`RST`），或 `scheme = "https"` / 出站 mTLS 回源时上游 TLS 握手校验失败（查看 `reason_detail` 中的 `sni=` 报错）。 |
| `ING_UPSTREAM_TIMEOUT` | `504` | `connection_timeout` | `UpstreamAppTimeout` | 后端 TCP 建连超时（`upstream_connect_secs`）、等待首字节超时（`upstream_first_byte_secs`）或响应体读取超时（`upstream_read_secs`）。 |
| `ING_UPSTREAM_NO_HEALTHY` | `503` | `destination_unavailable` | `UpstreamNotAvailable` | 上游池内所有子集群实例均被主动健康检查（`/ping`）或连续被动失败熔断摘除。若配置了 HTTPS/mTLS 回源，重点核对 `tls_sni`、`tls_ca_path` 与出站客户端证书是否过期。 |
| `ING_UPSTREAM_BLACKHOLE` | `503` | `destination_unavailable` | `UpstreamNotAvailable`（过载卸流） | 命中两级 GSLB 中的 `BLACKHOLE` 权重比例，网关主动抛流保护后端。 |
| `ING_UPSTREAM_PROTOCOL` | `502` | `http_response_error` | `InvalidUpstreamProtocol` | 后端返回非法 HTTP 报文，或在发送请求/等待响应头期间后端连接意外重置（`BrokenPipe` / `ConnectionReset`）。 |

### 3. 客户端接入、认证与请求格式异常

| 状态值 (`reason_code`) | 默认 HTTP 状态码 | RFC 9209 `error` | 对标 `g3tiles` 状态 | 含义说明与排查方向 |
| --- | --- | --- | --- | --- |
| `ING_AUTH_FAILED` | `401` | `access_denied` | `ClientAuthFailed` | 路由挂载的 `auth` 插件校验未通过（Basic / Bearer / JWT HS256 凭据缺失或错误）。 |
| `ING_BAD_REQUEST` | `400` | `http_request_error` | `InvalidClientProtocol` | 请求头缺失合法 `Host`、请求体读取中断或 HTTP 语法畸形。 |
| `ING_MALFORMED_PATH` | `400` | `http_request_error` | `InvalidClientProtocol` | 监听器设置 `slash_mode = "reject"` 时收到含连续斜杠（如 `///ping`）的请求路径。 |
| `ING_FP_DOMAIN_FRONTING` | `421` | `access_denied` | `InvalidClientProtocol`（域前置） | 客户端 TLS 握手 `SNI` 与 HTTP `Host` 头不一致，阻断域前置绕过。 |

> **注：TLS 握手层直接断开**（如入站 `client_auth = "require"` 未带客户端证书、`ssl_reject_handshake = true` 未知 SNI）发生在 HTTP 解析之前，不会产生 HTTP 状态码，排查方法见 [Ingress 排障手册 §2.0](../runbook-ingress-troubleshooting.md#20-https--双向-mtls-握手阶段直接失败无任何-http-状态码返回)。
>
> **Keyless 签名失败同样发生在握手阶段**：`ING_TLS_KEYLESS_UNREACHABLE`（端点不可达）、`ING_TLS_KEYLESS_TIMEOUT`（超出 `timeout_ms`）、`ING_TLS_KEYLESS_DENIED`（`key_id` 未登记、客户端 CN 未授权、签名算法被禁或 TLS 1.2 握手）、`ING_TLS_KEYLESS_OVERLOADED`（并发签名或服务端队列已满）与 `ING_TLS_KEYLESS_ERROR`（服务端签名失败）不会出现在 HTTP 响应或黑匣子中，但会写入边缘节点的 `WARN` 日志（`ingress keyless TLS handshake failed`），并计入 `ferry_trace_reason_total{direction="ingress",code="ING_TLS_KEYLESS_*"}`。进一步排查可查看 `ferry-keyless` 的签名审计日志，或用 `ferry-ctl cert test-keyless --endpoint <addr> --key-id <id>` 复现。

### 4. 路由、安全策略、配额与外审拦截

| 子类 | 状态值 (`reason_code`) | 默认 HTTP 状态码 | RFC 9209 `error` | 触发条件与排查工具 |
| --- | --- | --- | --- | --- |
| 路由未命中 | `ING_NO_ROUTE` | `404` | `destination_not_found` | 未命中任何租户/路由规则（含 `optional` mTLS 路由因缺少 `mtls:verified` 跳过）。使用 `POST /api/ingress/simulate` 查看逐条路由跳过原因。 |
| IP 与指纹准入 | `ING_IP_ACL_DENY` | `403` | `access_denied` | 客户端真实 IP 命中 `ip_acl` 黑名单或不在白名单 CIDR 内。 |
| IP 与指纹准入 | `ING_FP_BLOCKED`<br/>`ING_FP_UA_MISMATCH` | `403` | `access_denied` | 命中 `JA4` 指纹封禁，或声明浏览器 `User-Agent` 但底层为脚本 TLS 栈（`ua_tls_mismatch`）。 |
| WAF 与蜜罐 | `ING_WAF_BLOCK`<br/>`ING_WAF_CHALLENGE` | `403` / `429` | `access_denied` | 异常评分超过 `ferry-waf` 阈值触发阻断或挑战（`Wartime` / `Lockdown` 态势下 `log_only` 自动提级为阻断）。 |
| WAF 与蜜罐 | `ING_HONEYPOT_TRAPPED` | 配置值（常为 `200`） | `access_denied` | 访问 `/.env`、`/.git/config` 等蜜罐路径，经 Tarpit 迟滞后返回伪造金丝雀响应。 |
| 速率、连接与 Token 限流 | `ING_RATE_LIMITED` | `429` | `limit_exceeded` | 触发 `rate_limit` 请求速率限制。 |
| 速率、连接与 Token 限流 | `ING_CONN_LIMIT_EXCEEDED` | `503` | `limit_exceeded` | 触发租户级或监听器级最大并发连接数上限（`tenants.<id>.max_conns`）。 |
| 速率、连接与 Token 限流 | `ING_LLM_TPM_LIMITED`<br/>`ING_LLM_RPM_LIMITED` | `429` | `limit_exceeded` | 超出 `llm_quota` 插件配置的每分钟大模型 Token 数（TPM）或请求数（RPM）配额。 |
| 内容 DLP 与外审 | `ING_DLP_BLOCK` | `403` | `access_denied` | 入站查询串或请求体命中敏感信息且 `dlp` 插件处于 `block` 模式。 |
| 内容 DLP 与外审 | `ING_AUDIT_ICAP_BLOCK` | `403` | `access_denied` | 外部 ICAP `REQMOD` 审计引擎判定拦截该请求。 |
| 级联防环 | `ING_PROXY_LOOP` | `508` | `proxy_loop_detected` | 多层 Ingress 级联时 `X-Ferry-Via` 检测到节点环路或超过 `trace.max_hops`。 |

### 5. 服务内部与外部适配器故障

| 状态值 (`reason_code`) | 默认 HTTP 状态码 | RFC 9209 `error` | 含义说明 |
| --- | --- | --- | --- |
| `ING_AUDIT_ICAP_FAIL_CLOSED` | `503` | `proxy_internal_error` | 外部 ICAP 审计服务不可达且配置为 `fail_closed`（或处于 `Wartime`/`Lockdown` 强制闭合态势）。 |
| `ING_PLUGIN_SHORTCIRCUIT` | 插件状态码 | `proxy_internal_error` | 未单独归类的插件短路返回了响应。 |
| `ING_INTERNAL_ERR` | `500` | `proxy_internal_error` | 未归类内部异常，结合 `request_id` 检索运行日志。 |

---

## 二、入站生命周期 8 阶段与 `Server-Timing` `StageSpan` 对照

> **响应头转义说明**：黑匣子 JSON（`GET /api/traces`）保留原始阶段名（如 `plugin:rate_guard`、`upstream_attempt#1`）；写入 HTTP `Server-Timing` 响应头时，按 W3C token 语法自动将 `:` 与 `#` 转为下划线 `_`（显示为 `<node>.plugin_rate_guard`、`<node>.upstream_attempt_1`）。

| 生命周期阶段 | 阶段职责 | Ingress 真实 `StageSpan` 名称 |
| --- | --- | --- |
| **1. `Created`** | 四级连接准入、可选 `PROXY protocol v1` / TLS 卸载、`JA3`/`JA4` 首包嗅探、租户与真实 IP 还原 | `client_identity` |
| **2. `Preparing`** | 路径斜杠规范化、路由与 Condition DSL 匹配、请求头/请求体插件链（ACL、WAF、限流、DLP）、分层缓存查找（含 `HIT`/`STALE`/`COALESCED_HIT`） | `route_match` → `plugin:<name>` → `cache_lookup` → `plugin_body:<name>` |
| **3. `LoggedIn`** | 入站 `auth` 插件或可信前置 SSO 头完成 `auth_user` / `auth_groups` 身份绑定 | `plugin:auth` (`outcome=ok`) |
| **4. `Connecting`** | ICAP 入源前外审、两级 GSLB 黑洞判定或上游实例选点与建连（失败/状态码重试逐次记录） | `audit_upstream` → `upstream_pick`（`BLACKHOLE` 短路时）/ `upstream_attempt#<n>` |
| **5. `Connected`** | 成功建立（或从 `HttpKeepAlivePool` 检出 `reused=true`）后端连接并收到上游响应首字节（TTFB） | `upstream_ttfb` (`outcome=ok`) |
| **6. `Replying`** | 命中内存直返（如 `/ping`）、本地静态文件服务、本地缓存短路返回，或完成 WebSocket `101` 升级握手 | `direct_response` / `static_fs` / `cache_lookup` (`HIT`\|`STALE`) / `websocket_handshake` |
| **7. `Relaying`** | 缓冲模式读取完整上游响应体并执行响应体插件（大模型真实 Token 对账回冲、动态压缩 `compress`），或流式 SSE / WebSocket 双向中继 | `response_transfer`（`buffered` 模式）/ `TrackedStreamBody`（`streaming` 模式）/ `websocket_tunnel` |
| **8. `Finished`** | 响应缓存写入、影子镜像 Shadow Diff 比对、审计与黑匣子指标落账 | `total` |

---

## 三、入站 `stage + reason` 联合排查实战

1. **停留在 `Preparing`（无 `upstream_attempt#*` / `upstream_ttfb`）+ `ING_NO_ROUTE` / `ING_WAF_BLOCK` / `ING_LLM_TPM_LIMITED`**
   - 请求在本地路由或插件层即短路返回，**后端源站收到的流量为 0**。无需排查后端健康度，直接用 `POST /api/ingress/simulate` 或检查 WAF/配额阈值。
2. **停留在 `Connecting`（`upstream_pick` 或 `upstream_attempt#1` 报错）+ `ING_UPSTREAM_NO_HEALTHY` / `ING_UPSTREAM_BLACKHOLE`**
   - 请求已命中路由，但未能选出健康后端。先查 `GET /api/ingress` 看 `gslb.BLACKHOLE` 是否非零；若所有实例均为 `healthy=false` 且开启了 `scheme = "https"` 或出站 mTLS，重点核对 `tls_sni` 与证书有效期。
3. **进入 `Connected` / `Relaying`（`upstream_ttfb` 或 `response_transfer` 耗时长）+ `ING_UPSTREAM_TIMEOUT` vs `200 OK`**
   - 若 `client_identity` + `route_match` 合计不足 `0.2ms`，而 `upstream_ttfb` 耗时高，瓶颈 100% 在上游应用处理慢；若 `upstream_ttfb` 很快但 `response_transfer` 耗时数秒且接口为 AI 大模型流式输出，说明该路由误配了 `buffering = "buffered"`，改为 `"streaming"` 即解。
4. **最终 `200 OK` 但被黑匣子自动捕获（`stages[]` 出现 `upstream_attempt#1` 且 `trigger_reasons` 含 `retried` 或 `fallback`）**
   - 展开 `domain_detail.attempts[]`：可精准定位是哪一台后端实例（或哪一个主模型子集群）在第一次尝试时超时/报 429，被 `retry` 或 `priority_failover` 无感兜底，从而在演变成全局故障前提前摘除亚健康节点。

---

## 四、入站排障常用命令

```bash
# 1. 发送分级单请求 X 光诊断（Level 2 看子集群与连接池复用，Level 3 看客户端 JA4 指纹与路由跳过链）
curl -i http://127.0.0.1:8080/v1/orders -H "Host: api.example.com" -H "X-Ferry-Trace: 3"

# 2. 仅查询入站域黑匣子异常记录与 ING_* 原因码分布
curl -s 'http://127.0.0.1:9090/api/traces?direction=ingress&limit=20' | jq
curl -s 'http://127.0.0.1:9090/api/traces/summary' | jq '[.reasons[] | select(.direction=="ingress")]'

# 3. 实时流式抓取入站异常请求
ferry-ctl tap --admin http://127.0.0.1:9090 --direction ingress --status-min 400
```

相关文档：[Ingress 配置参考](ingress-config.md) · [Ingress 排障手册](../runbook-ingress-troubleshooting.md) · [`Server-Timing` 耗时拆账指南](../runbook-trace-and-timing-analysis.md)。
