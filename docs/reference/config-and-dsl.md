# 公共底座配置、Condition DSL 与控制面接口参考手册

本手册仅收录 **Ingress 与 Egress 双域共用**的全局底座配置块、插件类型、预编译条件表达式（Condition DSL）字典、`X-Ferry-Trace` 诊断等级以及 `:9090` 控制面接口。

- **入站反向代理 / API 网关 / mTLS 专属配置**：请查阅 [Ingress 入站域配置参考手册](ingress-config.md)。
- **出站正向代理 / 反 SSRF / Selective MITM 专属配置**：请查阅 [Egress 出站域配置参考手册](egress-config.md)。

---

## 一、全局公共底座配置块

所有敏感凭据字段（如管理员 Token、代理密码、API Key、HMAC 密钥）统一支持字面量、`env://ENV_VAR_NAME` 或 `file:///abs/path/to/secret`。

| 配置块 | 支持热重载 (`SIGHUP`) | 职责说明 |
| --- | --- | --- |
| `[basic]` | `admin_addr` 改端口需重启 | 节点名称 `name`（出现在 `Proxy-Status` / `X-Ferry-Via` 中）、工作线程数 `threads`、`graceful_shutdown_secs`、`admin_addr` 与全局超时 `[basic.timeouts]` |
| `[admin]` | 是 | `:9090` 控制面认证开关 `require_auth`、`public_metrics`、`tokens` / `users` 与四角色（`admin` / `ops` / `sec` / `auditor`）权限映射 |
| `[tls]` | 是（`storage_dir` 不变时） | 双域共享的内置 PKI：`auto_mode = "local_ca" \| "self_signed" \| "off"`、`storage_dir`（持久化 `ferry-local-ca.crt/.key`）、`on_demand_sni`（256 条有界缓存）与 `extra_sans`（同时服务 Ingress `:8443` Auto-TLS 与 Egress Selective MITM） |
| `[connections]` | 是 | `ferry-conn` 长连接底座：全局/单 IP 并发连接上限、`soft_watermark_ratio`（默认 85% 软水位）、内核 `TCP Keepalive` 参数、`relay_buffer_size_bytes`（默认 4KB）与 `idle_timeout_secs` / `max_lifetime_secs` |
| `[fingerprint]` | 是 | `ferry-fingerprint` 被动指纹引擎：`enabled`、`egress_connect_sniff`（零解密嗅探 `CONNECT` 首包 `JA4`）、`inject_upstream_headers` 与 `known_ja4` 标签表 |
| `[trace]` | 是 | `ferry-trace` 观测安全：`FlightRecorder` 容量 `max_entries`（默认 500）、慢请求阈值 `slow_threshold_ms`、`max_hops`（默认 8）、`trusted_cidrs`（默认环回 + RFC 1918 私网）与 `hmac_secret` |
| `[geo]` | 是 | 本地 CIDR 到国家码（ISO 3166-1 alpha-2）、宏观大区（`EU`/`APAC`/`NA`）及 `ASN` 的映射表 |
| `[audit]` / `[audit.dlp]` | 是 | WORM SHA-256 防篡改 JSONL 审计链路径、外部 ICAP `REQMOD` 地址与故障开闭模式，以及全局载荷 DLP 扫描器 |
| `[streams.<name>]` | 改端口需重启 | L4 四层透明流代理：`protocol = "tcp" \| "udp"`、`listen`、`allow_cidrs` / `deny_cidrs`、出向 `proxy_protocol_v1` 与后端目标列表 |

---

## 二、可复用插件目录：`[plugins.<name>]`

插件通过 `category` 声明类型，定义一次后可按名称挂载到任意 `[ingress.routes.*]` 或 `[egress.policies.*]` 的 `plugins = [...]` 列表中（每个插件均支持附加 `condition` 按条件触发）：

| `category` | 适用域 | 核心功能 |
| --- | --- | --- |
| `"ip_acl"` | 双域 | 客户端真实 IP 白名单 / 黑名单 CIDR 准入控制 |
| `"rate_limit"` | 双域 | `token_bucket` / `gcra` / `sliding_window` 速率限制与并发连接限制（支持按 `client_ip`、`ja4` 指纹、`tenant`、`header:<Name>` 等维度计数） |
| `"dlp"` | 双域（含 Egress MITM） | 查询串与请求体敏感数据检测（`api_key`、`cloud_credential`、`private_key`、Luhn `credit_card`、Mod 11-2 `cn_id`、`prompt_injection` 与自定义正则），支持 `mask` 原位脱敏、`block` 403 拦截与 `audit_only` |
| `"llm_quota"` | 双域（含 Egress MITM） | 大模型双桶配额（`rpm` + `tpm`），请求前 BPE 预估扣减、响应后按 `usage.total_tokens` 真实消耗差额回冲对账 |
| `"fingerprint"` | 双域 | 阻断或审计 `JA4` 黑名单、`ua_tls_mismatch`（伪造浏览器 UA 的脚本协议栈）及 `domain_fronting`（`421` 域前置） |
| `"waf"` | 双域 | 无锁异常评分 WAF（SQLi / XSS / LFI / SSRF / 扫描器特征，支持 `block` / `log_only` / `challenge` 及战时态势自动提级） |
| `"audit_log"` | 双域 | 结构化访问与安全审计落盘 / 触发留痕 |
| `"tag"` | 双域 | 为命中条件的请求打上自定义染色标签（供后续插件或 `has_tag(...)` 判断） |
| `"auth"` | 主要用于 Ingress | 入站业务路由认证（`mode = "basic" \| "bearer" \| "jwt_hs256"`）（注：Egress 代理 `407` 认证直接在 `[egress.listeners.*]` 配置） |
| `"honeypot"` | 主要用于 Ingress | 诱捕敏感扫描路径（如 `/.env`、`/.git/config`），施加 Tarpit 延迟并返回带金丝雀标记的伪造响应 |
| `"compress"` | 主要用于 Ingress | 基于 `Accept-Encoding` Q 值协商的 `zstd` / `br` (`Brotli`) / `gzip` 动态响应压缩 |
| `"headers"` | 双域 | 请求/响应头增删改（`request_set` / `request_remove` / `response_set` / `response_remove`，自动跳过空值变量插值） |
| `"rewrite"` | 主要用于 Ingress | URI 路径前缀剥离（`strip_prefix`）或正则替换（`regex` + `replacement`） |
| `"redirect"` | 主要用于 Ingress | HTTP 重定向（`location` 目标地址 + `status` 状态码，默认 `302`） |

> **自定义鉴权与 Wasm 扩展路线说明**：关于如何对接外部业务鉴权服务（`ForwardAuth`）以及 Ferry 对受控轻量 Wasm 插件沙箱的架构取舍，详见 [RFC 20：三层扩展梯队、`ForwardAuth` 与受控轻量 Wasm 沙箱](../20-extensibility-forward-auth-and-wasm-design.md)。

---

## 三、Condition DSL 条件表达式字典（`crates/ferry-expr`）

### 1. 运算符与内置函数

- **运算符**（优先级由高到低）：`(...)` → `!` → `==` / `!=` / `<` / `<=` / `>` / `>=` / `in ["A", "B"]` / `contains "sub"` → `&&` → `||`。
- **内置函数**：
  - `req.path_prefix("/v1/")` -> `Bool`
  - `req.header("X-Canary")` -> `String`（大小写不敏感）
  - `req.header_absent("Authorization")` -> `Bool`
  - `req.query("version")` / `req.cookie("sid")` -> `String`
  - `cidr_match(req.client_ip, "10.0.0.0/8")` -> `Bool`
  - `regex_match(req.path, "^/v[0-9]+/")` -> `Bool`（线性 DFA，防回溯）
  - `hash_mod(req.client_ip, 100)` -> `Int`（`0..99` 灰度分桶）
  - `has_tag("mtls:verified")` -> `Bool`
  - `in_group("engineering")` -> `Bool`

### 2. 内置上下文变量与适用域标注

| 变量名 | 类型 | 适用域 | 取值说明 |
| --- | --- | --- | --- |
| `traffic.direction` | `String` | 双域通用 | `"ingress"` 或 `"egress"` |
| `req.method` · `req.scheme` · `req.proto` | `String` | 双域通用 | HTTP 方法（`"GET"`/`"POST"`/`"CONNECT"`）、`"http"`/`"https"`、`"HTTP/1.1"`/`"HTTP/2.0"` |
| `req.host` · `req.path` | `String` | 双域通用 | 请求主机与路径（Egress 未解密 `CONNECT` 隧道中 `req.path` 为 `host:port`，Selective MITM 解密后为真实内层路径如 `"/v1/chat/completions"`） |
| `req.client_ip` · `req.content_length` | `String` / `Int` | 双域通用 | 客户端真实 IP 与请求体长度 |
| `conn.vip` · `conn.port` | `String` / `Int` | 双域通用 | 当前接收监听器的本地绑定 IP 与端口 |
| `auth.user` | `String` | 双域通用 | Ingress 认证用户或 Egress `Proxy-Authorization` 认证用户名 |
| `geo.country` · `geo.region` · `geo.asn` | `String` / `Int` | 双域通用 | 客户端 IP 所属国家码、宏观大区与自治系统号 |
| `tls.sni` · `tls.alpn` · `tls.version` | `String` | 双域通用 | 客户端 TLS `ClientHello` 的 `SNI`、`ALPN` 与版本（Egress 需在 Selective MITM 内层或连接关闭审计阶段可见） |
| `fp.ja4` · `fp.ja3` · `fp.ja4h` | `String` | 双域通用 | 被动提取的 TLS `JA4`、`JA3` 与 HTTP `JA4H` 指纹 |
| `fp.family` · `fp.device` | `String` | 双域通用 | 客户端协议栈家族（`chrome`/`curl`/`python` 等）与设备形态（`browser`/`cli`/`sdk`/`bot`） |
| `fp.ua_mismatch` · `fp.domain_fronting` | `Bool` | 双域通用 | UA 与底层协议栈不匹配、`TLS SNI != HTTP Host` 域前置标记 |
| **`tenant.id`** | `String` | **仅 Ingress** | 匹配到的入站多租户 ID（Egress 固定为 `"default"`） |
| **`dst.host`** · **`dst.port`** | `String` / `Int` | **仅 Egress** | 出站代理请求解析出的目标主机名/IP 与目标端口（如 `"api.openai.com"`、`443`） |

---

## 四、`X-Ferry-Trace` 五级诊断响应头（双域通用）

在 `[trace] trusted_cidrs` 内直接传整数等级（大于 `4` 按 `4` 处理），跨公网使用 `ferry-ctl trace-token --level <1|2|3|4>` 签发防篡改令牌。

> **`trusted_cidrs` 默认值**：`127.0.0.1/32`、`::1/128`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`。即**默认情况下整个 RFC 1918 内网都可免签名获取内部诊断信息**；若内网并非完全可信，或 Ferry 前置的负载均衡以私网 IP 转发公网流量且未还原真实客户端 IP，请显式收窄为 `["127.0.0.1/32", "::1/128"]` 或指定运维网段。

| 等级 | 触发头 | 返回头集合 |
| --- | --- | --- |
| **`0`（默认）** | 不携带 | `2xx`/`3xx` 仅含 `x-request-id`；`>= 400` 附加隐藏节点拓扑的脱敏 `Safe` `proxy-status` |
| **`1`** | `X-Ferry-Trace: 1` | `x-request-id` + `x-trace-id` + 含节点名与 `next-hop` 的 `Verbose` `proxy-status` + 精简阶段耗时 `server-timing` |
| **`2`** | `X-Ferry-Trace: 2` | Level 1 + `server-timing` 附带 `;desc="..."` 明细 + `x-ferry-diag`（选路/策略、连接复用状态、缓存/反 SSRF 决策） |
| **`3`** | `X-Ferry-Trace: 3` | Level 2 + `x-ferry-diag-client`（IP 来源、Geo、`JA4`/`JA4H` 指纹）+ `x-ferry-diag-match`（规则跳过链与 Egress DNS 解析结果） |
| **`4`** | `X-Ferry-Trace: 4` | Level 3 + `x-ferry-diag-net`（Egress：DNS 解析器/策略/缓存 `HIT\|MISS`、出口网卡与源 IP 绑定、TLS 模式、实际拨号地址；Ingress：`scheme`、监听器、上游、子集群与实际拨号地址） |

---

## 五、控制面（`:9090`）核心接口与四角色 RBAC 权限表

| 接口路径 | 方法 | 所属域 | 允许角色 | 说明 |
| --- | --- | --- | --- | --- |
| `/ping` | `GET` | 全局（免密） | 全部 | 存活与摘流探针（`200 pong\n` / `503 draining\n`） |
| `/metrics` | `GET` | 全局 | `auditor` / `ops` / `sec` / `admin`（`public_metrics=true` 时免密） | Prometheus 全量指标导出 |
| `/api/metrics/realtime` | `GET` | 双域共享 | `auditor` / `ops` / `sec` / `admin` | 15 分钟滑动窗口实时请求量、状态码、P95/P99 与最近异常事件 |
| `/api/health` · `/api/whoami` | `GET` | 全局 | `auditor` / `ops` / `sec` / `admin` | 节点健康摘要与当前凭据角色自省（兼容别名 `/api/auth/whoami`） |
| `/api/ingress` · `/api/routes` | `GET` | **Ingress** | `auditor` / `ops` / `sec` / `admin` | 入站监听器、租户、路由与上游健康拓扑 |
| `/api/ingress/simulate` | `POST` | **Ingress** | `ops` / `sec` / `admin` | 入站路由、Geo、用户组与 Condition 干跑仿真（兼容别名 `/api/simulate`） |
| `/api/cache/stats` · `/api/cache/purge` | `GET` / `POST` | **Ingress** | `GET`: 全角色；`POST`: `ops` / `admin` | 分层缓存命中统计与按精确键/前缀/全量清理 |
| `/api/egress` | `GET` | **Egress** | `auditor` / `ops` / `sec` / `admin` | 出站监听器、出网策略与 Escaper 拓扑 |
| `/api/egress/simulate` | `POST` | **Egress** | `ops` / `sec` / `admin` | 出站域名/端口策略、反 SSRF 与 `mitm_action` 干跑仿真 |
| `/api/streams` | `GET` | **L4** | `auditor` / `ops` / `sec` / `admin` | 四层 TCP/UDP 流代理实例与目标状态 |
| `/api/tls/status` · `/api/tls/ca.crt` | `GET` | 双域共享 | `auditor` / `ops` / `sec` / `admin` | 静态/动态证书到期剩余天数表、MITM 状态与 `LocalRootCa` 根证书下载 |
| `/api/conn_pool/stats` | `GET` | 双域共享 | `auditor` / `ops` / `sec` / `admin` | 上游 HTTP/HTTPS Keep-Alive 连接池命中率与空闲连接统计 |
| `/api/mirror/stats` · `/api/mirror/diffs` | `GET` / `DELETE` | 双域共享 | `GET`: 全角色；`DELETE`: `ops` / `admin` | 旁路流量镜像投递统计与主/影响应 Shadow Diff 差异记录 |
| `/api/traces` · `/api/traces/{id}` · `/api/traces/summary` · `/api/traces/tap` | `GET` / `DELETE` | 双域共享 | `GET`: 全角色；`DELETE`: `ops` / `sec` / `admin` | 黑匣子查询（支持 `?direction=ingress\|egress` 过滤）、原因码汇总与实时 Live Tap |
| `/api/conns` · `/api/conns/stats` · `/api/conns/kill` · `/api/conns/drain` | `GET` / `POST` | 双域共享 | `kill`: `ops`/`sec`/`admin`；`drain`: `ops`/`admin` | 50K 长连接实时表、并发水位、精准踢流与优雅摘流 |
| `/api/audit/stats` · `/api/audit/recent` · `/api/fingerprints/stats` | `GET` | 双域共享 | `auditor` / `ops` / `sec` / `admin` | WORM 审计哈希链、出境字节统计与 `JA4`/`JA4H` 指纹分布 |
| `/api/security/posture` | `GET` / `POST` | 双域共享 | `GET`: 全角色；`POST`: `sec` / `admin` | 查询或 0ms 原子切换四级战时安全态势（`normal`/`alert`/`wartime`/`lockdown`） |

> **配置热重载机制说明**：出于最小攻击面原则，`:9090` 不暴露远程重载写接口；修改配置文件并执行 `ferry -c <path> --test` 预检通过后（拼写错误或尚未实现的字段会以 `unknown field` 报错；`v0.2.0-alpha.2` 及更早版本会静默忽略这些字段），`FileConfigStore` 会在 2 秒内自动监听变更并完成 `ArcSwap` 原子热重载，也可显式向进程发送 `kill -HUP <pid>`（详见[预检、热重载与回滚指南](../guides/reload.md)）。

相关文档：[Ingress 配置参考](ingress-config.md) · [Egress 配置参考](egress-config.md) · [状态码与阶段总导航](task-stages-and-reason-codes.md)。
