# Ingress 链路排障手册（Runbook）

> **适用范围**：`ferry-ingress`（入站监听 / TLS / 双向 mTLS / 真实 IP / Geo / 身份 / 路由 / 插件管线 / 多级缓存 / `ferry-audit` 入源审计）与 `ferry-upstream`（GSLB / SubCluster / 负载均衡 / HTTPS 回源 / 重试 / 熔断 / 镜像 / 降级），覆盖单层与多层 Ingress 级联场景。
> **Ingress 专属参考手册**：[Ingress 状态码与阶段手册 (`ING_*`)](reference/ingress-stages-and-reason-codes.md) · [Ingress 配置参考](reference/ingress-config.md) · [公共底座与 DSL 参考](reference/config-and-dsl.md)

---

## 1. 30 秒黄金分诊清单（先看这 4 步再猜原因）

接到告警或用户报障后，按顺序执行以下 4 步，通常 30 秒内就能收敛故障域：

```bash
# 1) 确认节点存活、运行模式与当前安全态势（排查是否处于 wartime/lockdown 严控态）
curl -s http://127.0.0.1:9090/ping
curl -s http://127.0.0.1:9090/api/health
curl -s http://127.0.0.1:9090/api/security/posture

# 2) 查看实时 15m 指标、5xx/拦截事件流与入源审计统计
curl -s http://127.0.0.1:9090/api/metrics/realtime | jq '{active_connections, s2xx, s4xx, s5xx, blocked, honeypot_hits, p95_ms, p99_ms, recent_events: .recent_events[0:5]}'
curl -s http://127.0.0.1:9090/api/audit/stats | jq '{ingress_upstream_audited, ingress_upstream_blocked, ingress_icap_errors}'

# 3) 查看路由与上游 SubCluster 探活状态（重点检查 healthy=false 或 BLACKHOLE>0）
curl -s http://127.0.0.1:9090/api/ingress | jq '.upstreams'

# 4) 复现一次请求，直接观察 X-Request-Id / Proxy-Status / Server-Timing / X-Cache-Status
curl -sv http://127.0.0.1:8080/v1/orders -H "Host: api.example.com"
```

> [!TIP]
> 也可以直接打开内嵌 Dashboard **`http://<node>:9090/ingress`**，一屏查看 KPI、路由表、上游 SubCluster 健康状态、最近 5xx/拦截事件与在线路由模拟器。

---

## 2. 按症状 / 状态码速查排障矩阵

### 2.0 HTTPS / 双向 mTLS 握手阶段直接失败（无任何 HTTP 状态码返回）

当客户端在收到 HTTP 状态行之前即断开（`FlightRecorder` 不会产生 L7 HTTP 记录，因为请求尚未完成 TLS 握手），使用 `curl -v` 观察 TLS Alert 关键字并用 `ferry-ctl cert` 离线核验：

| 客户端报错特征（`curl -v` / TLS Alert） | 根因定位 | 排查与处置步骤 |
| :--- | :--- | :--- |
| `tlsv13 alert certificate required` | 监听器配置了入站强制双向认证 `client_auth = "require"`，但客户端未出示证书（或前置四/七层 LB 提前卸载了 TLS 未透传原始 TLS 流） | 1. 客户端补齐 `--cert client.crt --key client.key`；<br/>2. 若同一端口需同时服务免证 `/ping` 与持证接口，将监听器改为 `client_auth = "optional"`，并在高敏路由上用 `condition = 'has_tag("mtls:verified")'` 管控（参见[双向 TLS 指南](guides/mtls.md)）。 |
| `tlsv13 alert unknown ca` | 客户端出示的证书签发机构（Issuer）不在监听器的 `client_ca_path` 信任包中 | 运行 `ferry-ctl cert inspect client.crt` 与 `ferry-ctl cert inspect <client_ca_path>` 核对 `Issuer CN`；若是根证书轮换期，将新旧两张 CA 证书拼接进同一个 PEM 文件后 `SIGHUP` 热重载。 |
| `alert bad certificate` / `unsupported certificate purpose` / `certificate expired` | ① 客户端证书缺少 `extendedKeyUsage = clientAuth`（例如误把 `ferry-ctl cert init` 生成的仅含 `serverAuth` 服务端叶证书当成客户端证书使用）；<br/>② 客户端或服务端证书已过期 | 1. 执行 `ferry-ctl cert inspect client.crt` 检查 `Not After` 与 `days_remaining`，执行 `ferry-ctl cert status` 查看网关侧全部追踪证书的剩余有效期；<br/>2. 重新签发包含 `extendedKeyUsage = clientAuth` 扩展的客户端证书。 |
| `alert protocol version` | 监听器开启了 `tls_min_version = "1.3"`，但老旧客户端仅支持 TLS 1.2 | 升级客户端 TLS 库，或在评估合规要求后将监听器调回 `tls_min_version = "1.2"`。 |
| 握手立即被拒绝 / `unrecognized name` | 监听器开启了防 IP 扫源 `ssl_reject_handshake = true`（且未启用 `auto_tls`），客户端请求未带 `SNI` 或域名未在 `[certificates.*]` 中注册 | 确认访问使用的是域名而非裸 IP，或将该域名补入对应 `[certificates.*] domains` 列表。 |

---

### 2.1 返回 `404 Not Found`（`ING_NO_ROUTE`）

**常见根因**：Host、Path、Tenant、国家/地区（`countries`/`regions`）、用户/组（`users`/`groups`）或 `condition` DSL 未命中任何 Route。

**定位步骤**：
1. 使用 CLI 或 Admin API 离线/在线模拟，直接看 `trace` 数组里**每一条路由为何被跳过**：
   ```bash
   # 本地配置文件模拟
   ferry-ctl simulate -c examples/ferry.toml \
     --host api.example.com --path /v1/orders \
     --ip 203.0.113.10 --country DE --user alice --group engineering

   # 或直接请求运行中节点的模拟接口
   curl -s -X POST http://127.0.0.1:9090/api/ingress/simulate \
     -H 'Content-Type: application/json' \
     -d '{"host":"api.example.com","path":"/v1/orders","client_ip":"203.0.113.10","country":"DE","user":"alice","groups":["engineering"]}' | jq
   ```
2. 重点核对 `trace[].reason`：
   - `tenant_mismatch`：检查 `[ingress.tenants.*]` 的 `hosts` / `vips` 归属。
   - `country_mismatch` / `region_mismatch`：检查上游 CDN/LB 出口 IP 是否已加入 `tenant.trusted_proxies`（否则 `geo.trusted_country_header` 会被安全忽略，防止客户端伪造国家头）。
   - `user_mismatch` / `group_mismatch`：确认上游 SSO 网关 IP 已加入 `trusted_proxies` 且配置了 `trusted_user_header` / `trusted_groups_header`。
   - `condition_false`：对照 `condition` 表达式检查请求头大小写或方法名。

---

### 2.1b 返回 `400 Bad Request`（`ING_MALFORMED_PATH`）或 `421 Misdirected Request`（`ING_FP_DOMAIN_FRONTING`）

| 状态码 / `reason` | 真正拦截点 | 排查与处置 |
| :--- | :--- | :--- |
| `400` / `ING_MALFORMED_PATH` | 监听器配置了严格斜杠策略 `slash_mode = "reject"`，而客户端请求路径含有连续斜杠（如 `///ping` 或 `/v1//orders`） | 若需兼容客户端 URL 拼接手误，将监听器改为默认的 `merge_slashes = true`（`slash_mode = "merge"`）即可自动折叠为 `/ping` |
| `421` / `ING_FP_DOMAIN_FRONTING` | `ferry-fingerprint` 检测到 **TLS 握手 `SNI` 域名与 HTTP `Host` 请求头不一致**（域前置攻击或客户端连接复用串域） | 检查客户端是否把不同域名的请求塞进了同一条 TLS 连接，或在确认安全的前提下调整 `[plugins.*] block_domain_fronting` |

---

### 2.2 返回 `403 Forbidden`（安全插件 / WAF / DLP / 指纹 / 审计拦截）

`403` 可能来自 6 个不同安全关卡，通过 `Proxy-Status` 原因码与最近事件 `reason` 秒级区分：

| 特征 / `reason` | 真正拦截点 | 排查与处置 |
| :--- | :--- | :--- |
| `ING_IP_ACL_DENY` / 插件 `ip_acl` | IP 黑白名单 | 检查 `[plugins.*]` `allow`/`deny` CIDR；若是反向代理后所有请求都被封，检查 `trusted_proxies` 是否遗漏了 LB 网段导致真实 IP 还原成了代理 IP |
| `ING_WAF_BLOCK` / `WAF_BLOCK_BANNED` | `ferry-waf` OWASP CRS 或自动封禁 | 查看响应 JSON 的 `rules` 与 `anomaly_score`（含 `920610` 域前置 / `920620` UA 伪装加分）；**重点检查当前是否处于 `wartime` / `lockdown` 态势** |
| `ING_DLP_BLOCK` | `ferry-audit::dlp` 或 `dlp` 插件命中高敏数据 | Prompt / 请求体中包含 OpenAI/AWS 密钥、私钥、Luhn 校验银行卡或身份证号；若需脱敏放行而非阻断，可将 `mode = "block"` 改为 `mode = "mask"` |
| `ING_FP_BLOCKED` / `ING_FP_UA_MISMATCH` | `ferry-fingerprint` (`fingerprint` 插件) | 客户端命中 `deny_ja4` / `deny_families`，或触发 `block_ua_mismatch = true`（声称浏览器 `User-Agent` 但底层为 Python/curl/Go 脚本 TLS 栈）；可用 `ferry-ctl fp stats` 查看指纹分布 |
| `ING_AUDIT_ICAP_BLOCK` | `ferry-audit` 外部 ICAP 审查 | 检查 `/api/audit/recent` 与 ICAP 侧策略日志 |
| 请求压根未到应用层直接 TCP 丢包 | `ferry-fw` (`nftables` / `pf`) 或 `ferry-conn` 连接上限 | 排查源 IP 是否在 `ferry-fw` 封禁集，或执行 `ferry-ctl conn stats` 检查是否触发了 `max_global_conns` / `max_conns_per_ip` 四层准入上限 |

---

### 2.3 返回 `429 Too Many Requests`（QPS 限流 / LLM Token 配额 / 人机挑战）

1. **检查响应 `Content-Type` 与 `Proxy-Status` 原因码**：
   - 返回 HTML `Ferry Edge Security Challenge`（`ING_WAF_CHALLENGE`）→ 触发了 WAF `challenge` 模式，客户端未携带或不支持 `__ferry_chal` Cookie。
   - `ING_LLM_TPM_LIMITED` / `ING_LLM_RPM_LIMITED` → 触发了 `llm_quota` 插件的大模型每分钟 Token 数（`tpm`）或每分钟请求数（`rpm`）上限，检查响应头 `X-RateLimit-Remaining-Tokens`。
   - `ING_RATE_LIMITED`（附带 `X-RateLimit-Limit` / `Retry-After`）→ 触发了 `ferry-ratelimit` QPS 限流。
2. **定位限流维度**：
   - 检查对应插件的 `key`（如 `client_ip+path`、`ja4` 指纹限流、`tenant`、`header:X-Api-Key`）、`algorithm`（`token_bucket` / `gcra` / `sliding_window`）以及并发连接上限 `max_conns`。
   - 若 NAT 出口共享 IP 误触发限流，优先确认 `trusted_proxies` 是否正确还原了客户端真实 IP，或改用 `key = "ja4"` / `header:X-Api-Key` / `auth_user` 维度限流。

---

### 2.4 返回 `502 / 503 / 504`（上游故障 / 熔断 / 租户连接满 / 摘流 / 超时）

1. **先看 `Proxy-Status`、`/ping` 状态与 `/api/metrics/realtime` 的 `recent_events`**：
   - `/ping` 返回 `503` `"draining\n"`：节点已执行 `ferry-ctl conn drain`（或正在优雅停机排空存量长连接），属预期摘流行为，通过 `ferry-ctl conn stats` 查看 `drain_state` 与剩余 `active_long_connections`。
   - `ING_CONN_LIMIT_EXCEEDED`（`503`）：命中租户级并发连接配额 `tenants.<id>.max_conns`（可能存在慢 SSE 流或 WebSocket 长连接占满配额，可用 `ferry-ctl conn ls --tenant <id>` 实时排查或 `ferry-ctl conn kill` 清理异常占坑连接）。
   - `ING_UPSTREAM_BLACKHOLE`（`503`）：查看 `/api/ingress` 中该 Upstream 的 `gslb.BLACKHOLE` 权重是否大于 0（演练或过载限流后忘了归零），以及 `ferry_blackhole_shed_total` 是否持续增长。
   - `ING_UPSTREAM_NO_HEALTHY`（`503`）：所有 SubCluster 实例均被主动探活（默认 `/ping`）或被动异常摘除。核对后端是否实现了 `GET /ping -> 200`；**若上游开启了 `scheme = "https"` 或出站 mTLS，重点核对**：① `targets` 写裸 IP（如 `10.0.1.20:8443`）时是否显式配置了匹配的 `tls_sni`；② `tls_ca_path` 是否信任后端服务端证书；③ `tls_client_cert_path` 客户端证书是否未过期且被后端 `client_ca_path` 信任（主动探活同样走完整 HTTPS/mTLS 握手，握手失败会直接将后端摘除为 `unhealthy`）。
   - `ING_UPSTREAM_CONNECT_ERR`（`502`）：后端进程未监听、端口写错、安全组拦截、容器网络不通，或 `scheme = "https"` 回源时上游 TLS / 出站 mTLS 握手校验失败（查看黑匣子 `reason_detail` 中的 `upstream TLS handshake failed (sni=...)` 具体报错）。
   - `ING_UPSTREAM_TIMEOUT`（`504`）：结合阶段耗时区分是建连慢（`upstream_connect_secs`）、上游处理慢（`upstream_first_byte_secs`）还是大响应体读慢（`upstream_read_secs`）。
   - `ING_AUDIT_ICAP_FAIL_CLOSED`（`503`）：外部 ICAP 服务宕机且配置为 `icap_fail_mode = "closed"`，**或当前安全态势处于 `wartime`/`lockdown`（自动强制升级为 `fail_closed`）**。

---

### 2.5 返回 `200 OK` 但业务行为异常（慢 / 卡顿 / 假数据 / 脏缓存）

| 现象 | 根因排查 | 解决方法 |
| :--- | :--- | :--- |
| **AI / SSE 流式响应攒几秒才一次性吐出** | 路由默认或误配为 `buffering = "buffered"` | 将该路由改为 `buffering = "streaming"`（自动热重载，无需重启） |
| **返回内容像 `.env` / 假 AWS 密钥且耗时固定偏慢** | 命中了 `honeypot` 主动防御蜜罐与焦油坑（`ferry_honeypot_hits_total` 上升） | 检查 `[plugins.honeypot_trap]` 的 `trap_paths` 与路由优先级，确保业务路径不在诱捕列表内 |
| **页面/接口返回旧数据** | 命中了多级缓存 L1/L2 或 SWR（查看响应头 `X-Cache-Status: HIT / STALE`） | 查 `GET /api/cache/stats`，执行精准或前缀刷新：`POST /api/cache/purge` |
| **跨国用户落到错误机房** | `GeoResolver` 匹配偏差或 `trusted_proxies` 缺失 | 用 `ferry-ctl simulate --ip <real_ip>` 验证解析出的 `geo.country` 与 `geo.region` |

---

## 3. 多层 Ingress 级联排障（Edge → Core → Cluster）

当请求穿过两层及以上 Ferry Ingress（如 `Edge-SG → Core-BJ → App`）时：

1. **看 `Proxy-Status` 列表直接定责哪一层**（RFC 9209：离源站最近的层在前，离客户端最近的层在后）：
   ```http
   Proxy-Status: ferry-core-bj; error=connection_timeout; details="ING_UPSTREAM_TIMEOUT",
                 ferry-edge-sg; received-status=504
   ```
   → 上例一眼确认：`ferry-edge-sg` 正常，超时发生在 `ferry-core-bj` 到后端之间。
2. **看 `Server-Timing` 算跨层专线耗时**：
   - `edge-sg.upstream_ttfb (48.5ms) - core-bj.upstream_ttfb (42.0ms) = 6.5ms` → 跨层网络 RTT 为 `6.5ms`，瓶颈在 `core-bj` 后端（`42.0ms`）。
3. **遇到 `508 Loop Detected`（`ING_PROXY_LOOP`）**：
   - 检查请求头 `X-Ferry-Via`（记录了已穿过的所有 `node_id`）与 `X-Ferry-Hop`，排查是否某层 Upstream 误指回了自己或上游边缘节点。
4. **跨节点拼接完整瀑布树**（按 `docs/13` 规划的观测工具链）：
   ```bash
   ferry-ctl trace <trace_id_or_request_id> \
     --admins http://edge-sg:9090,http://core-bj:9090
   ```

---

## 4. 应急止血操作速查

```bash
# 1) 紧急切换安全态势（0ms 无锁生效：normal | alert | wartime | lockdown）
#    红蓝对抗/遭受攻击时一键升级 wartime；若怀疑战时误杀正常流量可秒切回 normal
curl -s -X POST http://127.0.0.1:9090/api/security/posture \
  -H 'Content-Type: application/json' \
  -d '{"posture":"normal"}'

# 2) 紧急刷新缓存（支持 exact key / prefix / all）
curl -s -X POST http://127.0.0.1:9090/api/cache/purge \
  -H 'Content-Type: application/json' \
  -d '{"prefix":"GET:api.example.com:/v1/"}'

# 3) 修改配置后先做静态预检，确认零报错再热重载（文件修改 2s 内自动生效，也可发 SIGHUP）
ferry -c /etc/ferry/ferry.toml --test
kill -HUP $(pidof ferry)

# 4) 变更完成后一键跑紫军防御基线回归（验证 /ping、WAF、蜜罐未退化）
ferry-ctl drill --ingress-addr 127.0.0.1:8080 --host api.example.com --skip-egress
```
