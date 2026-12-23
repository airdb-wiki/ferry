# Ingress 入站域配置参考手册

本手册仅收录 **Ingress 入站域**（反向代理、API 网关、CDN 缓存、入站/出站双向 mTLS 与大模型多上游 Failover）专属的配置块。

- **出站正向代理配置**请查阅 [Egress 出站域配置参考手册](egress-config.md)。
- **双域共用配置**（`[basic]`、`[admin]`、`[tls]`、`[connections]`、`[fingerprint]`、`[trace]`、`[audit]`、`[plugins.*]`、Condition DSL 与 `:9090` 接口）请查阅 [公共底座、Condition DSL 与控制面参考](config-and-dsl.md)。

---

## 一、入站监听器：`[ingress.listeners.<name>]`

定义入站流量接收端口、HTTP 协议族、TLS 卸载、入站双向认证（Inbound mTLS）与路径斜杠规范化策略。注：新增或修改监听 `addr` 需重启进程，其余路由/证书/插件属性支持 `SIGHUP` 热重载。

| 字段 | 类型 / 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `addr` | `String` | 必填 | 监听地址（如 `"0.0.0.0:8080"`、`"[::]:8443"`） |
| `protocols` | `Vec<String>` | `["http1", "http2"]` | 应用层协议（TLS ALPN 自动按此协商 `h2` 与 `http/1.1`） |
| `tls` | `Bool` | `false` | 开启入站 TLS 卸载 |
| `auto_tls` | `Option<Bool>` | 自动推导 | 当未配置静态 `[certificates.*]` 且 `[tls] auto_mode != "off"` 时默认自动激活零配置 `LocalRootCa` 动态签发 |
| `ssl_reject_handshake` | `Bool` | `true` | 客户端 `SNI` 未匹配已注册证书时直接在 TLS 握手层拒绝（防 IP 直接扫源泄漏默认证书） |
| `default_cert` | `Option<String>` | `None` | 当 `ssl_reject_handshake = false` 时兜底使用的 `[certificates.<name>]` 名称 |
| `tls_min_version` | `"1.2" \| "1.3"` | `"1.2"` | 最低允许 TLS 版本；设为 `"1.3"` 时仅接受 TLS 1.3 握手 |
| `client_auth` | `"none" \| "optional" \| "require"` | `"none"` | 入站 mTLS 模式：`"require"` 强制校验客户端证书（无证直接在 TLS 层断开）；`"optional"` 允许无证通过但仅对持合法证书请求注入身份头与 `mtls:verified` 标签 |
| `client_ca_path` | `Option<String>` | `None` | 校验入站客户端证书链的 PEM 根证书路径（支持多 CA 拼接 Bundle 用于零停机轮换；`optional` / `require` 时必填） |
| `proxy_protocol` | `Bool` | `false` | 解析前置 L4 负载均衡器发来的 `PROXY protocol v1` 首行以还原真实客户端 IP |
| `max_conns` | `Option<u64>` | `None` | 单监听器最大并发连接数配额（归入 `ferry-conn` 四级准入水位） |
| `merge_slashes` | `Bool` | `true` | 在路由匹配、WAF 与缓存键计算前将连续 `'/'` 折叠为单 `'/'`（如 `///ping` → `/ping`），防路径解析差异绕过 |
| `slash_mode` | `Option<String>` | `"merge"` | 显式覆盖连续斜杠行为：`"merge"`（原地折叠）、`"redirect"`（返回 `308`）、`"reject"`（返回 `400 ING_MALFORMED_PATH`）、`"preserve"`（原样保留） |

**入站 mTLS 身份头防伪造保证**：所有入站请求（含明文端口与 `optional` 无证请求）在入口处均会**先无条件删除**外部自带的 `x-ferry-client-cert-cn` 与 `x-ferry-client-cert-sha256`；仅当客户端证书通过 `client_ca_path` 与 `EKU = clientAuth` 校验后，才写入实测的 `x-ferry-client-cert-cn`、`x-ferry-client-cert-sha256` 并打上 `mtls:verified` 标签（实操见[双向 TLS 指南](../guides/mtls.md)）。

---

## 二、静态证书与分层缓存存储：`[certificates.<name>]` · `[storages.<name>]`

### 1. 静态证书（`[certificates.<name>]`，支持 `SIGHUP` 热重载）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `cert_path` | `String` | 服务端证书链 PEM 文件路径（自动纳入 `GET /api/tls/status` 与 `ferry_tls_cert_days_remaining` 到期监控） |
| `key_path` | `String` | 私钥 PEM 文件路径（支持 PKCS#8 / SEC1 EC / PKCS#1 RSA）；`keyless = true` 时**禁止填写**，其余情况必填 |
| `domains` | `Vec<String>` | 绑定的精确域名或泛域名（如 `["api.example.com", "*.shop.example.com"]`） |
| `keyless` | `Bool` | 默认 `false`；设为 `true` 时本节点不持有私钥，握手签名委托给 `[ingress.keyless]` 指定的 `ferry-keyless` |
| `key_id` | `Option<String>` | `ferry-keyless` 上登记的密钥标识；省略时使用证书配置名 |

#### 远端签名集群（`[ingress.keyless]`）

任一证书设置 `keyless = true` 时必须配置（设计见 [RFC 22](../22-keyless-ssl-and-ingress-key-isolation-design.md)）。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `endpoints` | `Vec<String>` | 必填 | 如 `["https://keyless-1.internal:9445"]` 或 `["unix:///run/ferry/keyless.sock"]`；轮询并依次故障转移 |
| `ca_cert_path` | `Option<String>` | `None` | 校验 `ferry-keyless` 服务端证书的 CA；端点使用 TLS 时必填。明文 TCP 端点仅允许回环地址 |
| `client_cert_path` / `client_key_path` | `Option<String>` | `None` | 本节点的 mTLS 客户端证书与私钥，须成对配置 |
| `timeout_ms` | `u64` | `300` | 单端点签名超时（毫秒） |
| `max_concurrent_handshakes` | `usize` | `512` | 全节点并发远端签名上限（所有监听器共享），超出立即失败 |

> **TLS 1.2 客户端**：`ferry-keyless` 默认只签 TLS 1.3 握手（`require_tls13_context_prefix = true`），TLS 1.2 握手会被拒签。建议在对应监听器显式设置 `tls_min_version = "1.3"`。

### 2. 多级缓存池（`[storages.<name>]`）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `memory_max_mb` | `usize` | `64` | L1 进程内内存缓存容量上限（MB） |
| `max_object_kb` | `usize` | `4096` | 允许缓存的单个响应体最大体积（KB） |
| `disk_dir` | `Option<String>` | `None` | 可选 L2 磁盘持久化缓存目录 |
| `default_ttl_secs` | `u64` | `60` | 默认缓存有效期（秒） |
| `stale_while_revalidate_secs` | `u64` | `30` | 过期后允许返回旧值并异步后台回源刷新的宽限窗口（秒） |

---

## 三、多租户隔离域：`[ingress.tenants.<name>]`

用于超大规模多业务线共享网关集群时的域名/VIP 隔离、租户独立可信代理链以及租户级连接数硬配额（未显式匹配时归入 `"default"` 租户）。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `hosts` | `Vec<String>` | 归属该租户的 `Host` 域名列表（精确或 `*.example.com`） |
| `vips` | `Vec<String>` | 归属该租户的本地接收 VIP 列表 |
| `trusted_proxies` | `Vec<String>` | 该租户信任的前置 CDN / LB CIDR 列表；**仅**当连接直接来源落在此列表内时，才信任 `X-Forwarded-For` 及下述身份透传头 |
| `trusted_ip_header` | `Option<String>` | 自定义真实 IP 提取头（未设时对可信前置按右起向左剥离 `X-Forwarded-For`） |
| `trusted_user_header` / `trusted_groups_header` | `Option<String>` | 前置 SSO 网关透传的已认证用户名与逗号分隔用户组请求头 |
| `max_conns` | `Option<u64>` | 租户级最大并发在途请求/长连接上限（超限返回 `503 ING_CONN_LIMIT_EXCEEDED`） |
| `default_upstream` | `Option<String>` | 租户兜底上游名称 |

---

## 四、入站路由：`[ingress.routes.<name>]`

路由在同一监听器内按 `priority` 降序（相同时按名称字典序）依次匹配。

| 字段 | 类型 / 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `listener` / `listeners` | `String` / `Vec<String>` | `""` (`"*"`) | 绑定的入站监听器；设为 `"*"` 或 `listeners = ["http_8080", "https_8443"]` 可单条路由同时覆盖双栈端口 |
| `tenant` | `String` | `"default"` | 限定仅在指定租户下生效（未配置多租户时默认归入 `"default"`） |
| `priority` | `i32` | `0` | 数值越大优先级越高 |
| `hosts` | `Vec<String>` | `[]`（不限） | 允许匹配的 `Host` 列表 |
| `path_exact` / `path_prefix` | `Option<String>` | `None` | 精确路径匹配（如 `"/ping"`）或前缀匹配（如 `"/v1/"`） |
| `countries` / `exclude_countries` / `regions` | `Vec<String>` | `[]` | 基于 `GeoResolver` 的国家码（`"CN"`、`"DE"`）或大区（`"EU"`、`"APAC"`）跨国路由过滤 |
| `users` / `groups` | `Vec<String>` | `[]` | 限定已认证用户或所属用户组 |
| `condition` | `Option<String>` | `None` | 预编译 Condition DSL 布尔表达式（如限定 HTTP 方法 `'req.method in ["GET", "POST"]'`，或 `'has_tag("mtls:verified") && req.header("X-Canary") == "true"'`） |
| `buffering` | `"buffered" \| "streaming"` | `"buffered"` | `"streaming"` 开启零缓冲流式转发（AI 大模型 SSE 流式响应必填，同时自动纳入 `ConnRegistry` 实时追踪） |
| `plugins` | `Vec<String>` | `[]` | 按声明顺序依次执行的 `[plugins.<name>]` 列表 |
| `upstream` | `String` | 必填 | 目标 `[ingress.upstreams.<name>]` 名称 |
| `cache` | `Option<RouteCacheConfig>` | `None` | `{ storage, ttl_secs, stale_while_revalidate_secs, coalesce }`（`coalesce = true` 开启 `Singleflight` 并发回源合并） |
| `mirror` / `mirrors` | `MirrorConfig` / `Vec` | `None` / `[]` | 异步零阻塞流量镜像与主/影响应实时 Shadow Diff（可指向另一 `upstream` 或 `endpoint = "host:port"`） |
| `fallback` | `Option<FallbackConfig>` | `None` | 上游全部失败时的静态降级响应 `{ status = 503, content_type = "...", body = "..." }` |

---

## 五、入站上游：`[ingress.upstreams.<name>]`

通过 `type` 区分三种上游类型：

### 1. `type = "upstream_pool"`（后端集群、两级 GSLB、HTTPS/mTLS 回源与多模型 Failover）

| 字段 | 类型 / 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `lb` | `"swrr" \| "wlc" \| "consistent_hash" \| "priority_failover"` | `"swrr"` | 平滑加权轮询、加权最小连接、一致性哈希或按 `failover_order` 确定性优先级故障转移 |
| `resolver` | `Option<String>` | `None` | 引用的 `[ingress.dns.<name>]`；省略时若存在 `[ingress.dns.resolver]` 则自动使用，否则走系统 DNS |
| `consistent_hash_key` | `Option<String>` | `None` | `lb = "consistent_hash"` 时的哈希键维度：`"client_ip"`、`"path"` 或 `"header:<Header-Name>"` |
| `scheme` | `"http" \| "https"` | `"http"` | `"https"` 开启加密回源（同时支持 WebSocket `wss://` 升级、HTTPS Keep-Alive 连接池复用与 HTTPS 主动探活） |
| `tls_sni` | `Option<String>` | 自动推导 | 回源握手 `SNI`；未设时按 `tls_sni` → 子集群/实例 `host_override` → `addr` 主机名推导（`targets` 写裸 IP 访问 HTTPS 源站时建议显式指定） |
| `tls_ca_path` | `Option<String>` | 系统信任库 | 校验上游服务端证书的自定义根证书 PEM 路径 |
| `tls_client_cert_path` / `tls_client_key_path` | `Option<String>` | `None` | 出站双向认证（Outbound mTLS）客户端证书链与私钥 PEM 路径（须成对配置） |
| `tls_insecure_skip_verify` | `Bool` | `false` | 跳过上游证书校验（仅限内网自签测试环境） |
| `slow_start_secs` | `u64` | `0` | 故障实例恢复后的权重线性爬坡秒数 |
| `gslb` | `BTreeMap<String, u32>` | `{}` | 两级跨机房流量分配权重（支持特殊键 `BLACKHOLE = <权重>` 按比例主动抛流抗过载） |
| `failover_order` | `Vec<String>` | `[]` | `lb = "priority_failover"` 时的子集群尝试顺序（如 `["primary_gpt4o", "backup_qwen"]`） |
| `targets` / `subclusters.<id>` | 列表 / 子表 | — | 后端目标 `{ addr, weight, model_override, host_override, api_key, path_override }`（`model_override` 可在多模型 Failover 时自动原位改写请求 JSON 中的 `"model"` 字段） |
| `retry` | `RetryConfig` | `{ max_tries = 1, budget_ratio = 0.2 }` | `{ max_tries, budget_ratio, on = ["connect_error", "timeout", "http_502", "http_503", "http_504"], allow_non_idempotent = false }`（多模型 Failover 场景可在 `on` 中加入 `"http_429"` 并开启 `allow_non_idempotent = true`） |
| `health_check` | `Option<HealthCheckConfig>` | `None` | `{ path = "/ping", interval_secs = 5, timeout_secs = 2, unhealthy_threshold = 2, healthy_threshold = 2 }` 后台主动探活 |

### 2. `type = "direct_response"`（网关内存直返）
- 字段：`status`（默认 `200`）、`content_type`（如 `"text/plain; charset=utf-8"`）、`body`（如 `"pong\n"`）。常用于 `/ping` 探针与静态拦截响应。

### 3. `type = "static_fs"`（本地静态文件服务）
- 字段：`root`（本地根目录路径）、`index`（默认首页文件名，默认 `"index.html"`）、`spa_fallback`（可选，单页前端应用未命中静态路径时回退的文件名，如 `"index.html"`）。

---

## 六、自定义回源 DNS：`[ingress.dns.<name>]`

解析上游 `targets` 中的域名，字段（`servers`、`timeout_ms`、`cache_ttl_secs`、`strategy`）及默认值与 [`[egress.dns.<name>]`](egress-config.md#五自定义出站-dnsegressdnsname) 完全一致，适用于 HTTP/HTTPS 与 WebSocket 回源。

相关文档：[本地入门](../guides/quickstart.md) · [反向代理实操](../guides/reverse-proxy.md) · [双向 TLS 指南](../guides/mtls.md) · [Ingress 状态码与阶段手册](ingress-stages-and-reason-codes.md) · [Ingress 排障手册](../runbook-ingress-troubleshooting.md)。
