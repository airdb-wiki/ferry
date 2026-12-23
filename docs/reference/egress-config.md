# Egress 出站域配置参考手册

本手册仅收录 **Egress 出站域**（正向代理、`HTTP CONNECT` 隧道、多维出网白名单、反 SSRF 私网隔离、多跳 `ProxyChain` 级联以及按域名 Selective HTTPS MITM + AI Prompt DLP）专属的配置块。

- **入站反向代理与 API 网关配置**请查阅 [Ingress 入站域配置参考手册](ingress-config.md)。
- **双域共用配置**（`[basic]`、`[admin]`、`[tls]`、`[connections]`、`[fingerprint]`、`[trace]`、`[audit]`、`[plugins.*]`、Condition DSL 与 `:9090` 接口）请查阅 [公共底座、Condition DSL 与控制面参考](config-and-dsl.md)。

---

## 一、出站监听器：`[egress.listeners.<name>]`

接收内部微服务、容器、AI Agent 或本机工作站发出的代理请求。注：新增或修改监听 `addr` 需重启进程；账密 `users`、`user_groups` 及关联策略支持 `SIGHUP` 零停机热重载。

| 字段 | 类型 / 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `addr` | `String` | 必填 | 代理监听地址（本机工作站常用 `"127.0.0.1:3128"`，企业内网出口常用 `"0.0.0.0:3128"`） |
| `protocol` | `String` | `"http_connect"` | 同时支持明文 HTTP 正向代理与 `HTTP CONNECT` 隧道（`v0.2.0` 规划扩展 `"socks5"` 与单端口嗅探 `"auto"`，见 [RFC 19](../19-workstation-egress-socks5-process-and-mitm-dlp.md)） |
| `require_auth` | `Bool` | `false` | 是否强制校验 `Proxy-Authorization: Basic ...` 凭据（未携带或校验失败返回 `407 EGR_AUTH_407`） |
| `users` | `BTreeMap<String, String>` | `{}` | 代理账号到密码的映射（密码支持字面量、`env://VAR` 或 `file:///path`） |
| `user_groups` | `BTreeMap<String, Vec<String>>` | `{}` | 用户名到用户组列表的映射，供出站策略按部门/角色做差异化出网授权 |
| `idle_timeout_secs` | `u64` | `30` | 监听器级空闲超时秒数 |
| `max_conns` | `Option<u64>` | `None` | 单出站监听器最大并发连接数上限 |

---

## 二、出站策略：`[egress.policies.<name>]`

同一出站监听器下的策略按 `priority` 降序（相同时按策略名字典序）依次评估。若某个出站监听器未定义任何显式策略，编译期会自动生成一条开启反 SSRF（`block_private_ips = true`）的默认直连放行策略。

| 字段 | 类型 / 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `listener` / `listeners` | `String` / `Vec<String>` | `""` (`"*"`) | 作用的出站监听器名；设为 `"*"` 或 `listeners = [...]` 可单条策略覆盖多个出站端口 |
| `priority` | `i32` | `0` | 数值越大越优先匹配 |
| `deny_domains` | `Vec<String>` | `[]` | 目标域名/IP 黑名单（**始终先于 `allow_domains` 评估**；命中立即返回 `403 EGR_POLICY_DENY_DOMAIN`，不再向下穿透低优先级策略） |
| `allow_domains` | `Vec<String>` | `["*"]` | 目标域名/IP 白名单；`*.example.com` 同时匹配根域名 `example.com` 与各级子域名；`["*"]` 表示不限目标域名/IPv4/IPv6（未匹配时跳过本策略继续尝试下一条） |
| `allow_ports` | `Vec<u16>` | `[]`（不限） | 允许访问的目标端口列表（如 `[80, 443]`；不在此列表内时跳过本策略） |
| `block_private_ips` | `Bool` | `true` | **反 SSRF 核心开关**：阻断目标字面量或 DNS 解析结果中出现的环回（`127.0.0.0/8`、`::1`）、RFC 1918 私网、链路本地、CGNAT 及云元数据地址（`169.254.169.254`、`fd00:ec2::254`），命中返回 `403 EGR_SSRF_PRIVATE_IP` |
| `countries` / `exclude_countries` / `regions` | `Vec<String>` | `[]` | 按客户端来源 IP 所属国家码或大区过滤出站策略 |
| `users` / `groups` | `Vec<String>` | `[]` | 限定仅对指定代理认证账号或用户组生效 |
| `condition` | `Option<String>` | `None` | 预编译 Condition DSL 表达式（支持出站专属变量 `dst.host`、`dst.port`、客户端指纹 `fp.ja4` / `fp.ua_mismatch` 及认证身份 `auth.user` / `in_group(...)`） |
| `mitm` | `Option<Bool>` | `None` | 单策略 Selective MITM 覆盖：`Some(false)` 强制该策略所有流量走 L4 零解密直通；`Some(true)` 对该策略命中的域名启用解密审查（仍受 `bypass_domains` Apple 硬豁免护栏约束）；`None` 按全局 `[egress.mitm] mitm_domains` 判定 |
| `plugins` | `Vec<String>` | `[]` | 挂载的插件链（常用：`dlp` 出境敏感数据脱敏/拦截、`llm_quota` Token 配额、`fingerprint` 脚本伪装拦截、`rate_limit` 限流） |
| `escaper` | `String` | 必填 | 命中该策略后使用的出站逃逸器 `[egress.escapers.<name>]`（兼容旧别名 `outbound`） |
| `mirror` / `mirrors` | `MirrorConfig` / `Vec` | `None` / `[]` | 明文 HTTP 或 Selective MITM 解密后内层 HTTPS 请求的旁路镜像（通过 `endpoint = "host:port"` 指定采集端） |

---

## 三、出站逃逸器：`[egress.escapers.<name>]`

决定流量通过策略校验后**如何离开当前节点**（支持 `SIGHUP` 热重载）。

### 1. `type = "direct"`（本机直接出网 / 多 IP 出口池）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `bind_ip` | `Option<String>` | `None`（内核选路） | 显式绑定出站 Socket 的本地源 IP（适用于多弹性公网 IP 出口服务器；需与目标 IPv4/IPv6 地址族一致） |
| `interface` | `Option<String>` | `None` | 绑定的网卡名（如 `"eth0"`），平台限制同下方 `type = "interface"` |
| `resolver` | `Option<String>` | `None` | 引用的 `[egress.dns.<name>]`；省略时若存在 `[egress.dns.resolver]` 则自动使用，否则走系统 DNS |
| `connect_timeout_secs` | `u64` | `10` | 目标 TCP 建连超时时间（秒） |

### 2. `type = "proxy_chain"`（多级企业代理级联）

将请求通过 `HTTP CONNECT` 隧道转发至下一跳父级代理（如内网区 `corp-bj` 级联至出海区 `dmz-hk`），自动传递 `traceparent`、`X-Ferry-Via` 防环头与已认证的 `X-Ferry-Trace` 诊断等级，并将父代理返回的 `Proxy-Status` 与 `Server-Timing` 拼接回传。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `proxy_addr` | `String` | 必填 | 父级代理 `host:port` 地址 |
| `username` / `password` | `Option<String>` | `None` | 向父级代理出示的 `Proxy-Authorization` 凭据（`password` 支持 `env://` 与 `file://`） |
| `connect_timeout_secs` | `u64` | `10` | 与父级代理建连及完成 `CONNECT` 协商的总超时秒数 |

### 3. `type = "deny"`（显式策略拒绝）
- 字段：`status`（默认 `403`）、`message`（默认 `"Egress target blocked by policy"`），命中返回 `EGR_ESCAPER_DENY`。

### 4. `type = "interface"`（按网卡出网）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `name` | `String` | 必填 | 网卡名（如 `"eth0"`）。只写 `name` 而省略 `type` 时自动识别为本类型 |
| `bind_ip` | `Option<String>` | `None` | 该网卡上的源 IP |
| `resolver` | `Option<String>` | `None` | 同 `direct` |
| `connect_timeout_secs` | `u64` | `10` | 目标 TCP 建连超时时间（秒） |

Linux 通过 `SO_BINDTODEVICE` 绑定网卡；macOS 等其他系统不支持该机制，必须同时配置 `bind_ip`，否则拨号报错。

---

## 四、按域名可选 HTTPS 解密与 Prompt DLP：`[egress.mitm]`

用于防止本地 AI Agent 或开发人员误将本机私钥、云 AK/SK 或敏感数据通过加密 HTTPS 发往外部大模型 API，同时通过**三道安全护栏**确保 Apple 系统服务与证书固定（Certificate Pinning）客户端 100% 稳定不报错。

> **前置要求**：启用 `enabled = true` 且使用默认的进程内签发（`cert_agent.mode = "in_process"`）时，全局 `[tls] auto_mode` 必须为 `"local_ca"`（建议同时设置 `[tls] storage_dir` 持久化根证书，通过 `ferry-ctl cert export-ca -o ferry-local-ca.crt` 导出并在客户端信任一次）。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enabled` | `Bool` | `false` | **护栏 1**：默认关闭，全网 `HTTPS CONNECT` 走零解密 L4 密文隧道（仅被动嗅探 `ClientHello` `JA3`/`JA4`） |
| `mitm_domains` | `Vec<String>` | `[]` | 允许执行动态证书解密审查的目标域名白名单（如 `["api.openai.com", "api.anthropic.com"]`） |
| `protect_apple_services` | `Bool` | `true` | **护栏 2a**：强制将 Apple 证书固定核心域（`*.apple.com`、`*.icloud.com`、`*.mzstatic.com`、`*.cdn-apple.com`、`*.aaplimg.com`、`*.apple-cloudkit.com`）并入豁免名单 |
| `bypass_domains` | `Vec<String>` | 内置 Apple 列表 | **护栏 2b**：硬豁免名单（**优先级高于 `mitm_domains` 与单策略 `mitm = true`**；同时校验 `CONNECT` 域名与隧道首包 `ClientHello` `SNI`，即使裸 IP 连接命中豁免 `SNI` 也会无损切回原始 TLS 直通） |
| `upstream_ca_path` | `Option<String>` | 系统根证书库 | Ferry 向远端真实 HTTPS 源站重加密握手时使用的自定义根证书包（未设时自动加载 `/etc/ssl/cert.pem` 或 `/etc/ssl/certs/ca-certificates.crt` 严格验签） |
| `upstream_insecure_skip_verify` | `Bool` | `false` | 跳过远端源站证书校验（**仅限离线单元测试或内网自签调试**，公网严禁开启） |
| `handshake_timeout_secs` | `u64` | `10` | 双端并行 TLS 握手超时秒数（注：**护栏 3** 自动检测隧道首字节，若非 `0x16` TLS 握手记录则立即无损回退 L4 直通） |

### 证书签发代理：`[egress.mitm.cert_agent]`

默认在 `ferry` 进程内签发 MITM 叶证书；需要把 CA 私钥移出数据面进程时，切换为独立的 `ferry-fcgen`（设计见 [RFC 21](../21-fake-cert-generator-and-ca-isolation-design.md)）。

| 字段 | 类型 / 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `mode` | `"in_process" \| "remote"` | `"in_process"` | 进程内签发或委托独立 `ferry-fcgen` |
| `transport` | `"uds" \| "mtls" \| "tcp"` | `"uds"` | 远端传输方式。响应中含叶证书私钥，`"tcp"` 为**明文**，仅允许回环端点，供本机调试 |
| `endpoints` | `Vec<String>` | `[]` | `remote` 模式必填，如 `["unix:///run/ferry/fcgen.sock"]` 或 `["10.0.10.21:9443"]`；多个端点轮询并依次故障转移 |
| `ca_cert_path` / `client_cert_path` / `client_key_path` | `Option<String>` | `None` | `transport = "mtls"` 时三项均必填，缺失会被预检拒绝 |
| `timeout_ms` | `u64` | `500` | 单端点签发超时（毫秒） |
| `cache_capacity` | `usize` | `4096` | 叶证书缓存条数上限 |
| `negative_cache_secs` | `u64` | `10` | 被拒签域名的负缓存秒数 |
| `on_error` | `"fail_closed" \| "passthrough"` | `"fail_closed"` | 签发失败时中止连接，或退回 L4 密文直通（**直通时不做 DLP 检查**） |

可用 `ferry-ctl cert test-fcgen --endpoint unix:///run/ferry/fcgen.sock` 探活。

---

## 五、自定义出站 DNS：`[egress.dns.<name>]`

为出口指定独立的上游 DNS（UDP 查询，响应截断时自动回退 TCP）。名为 `resolver` 的条目会自动成为未显式指定 `resolver` 的出口的默认解析器；完全不配置时使用系统 DNS。`proxy_chain` 出口的目标域名由父代理解析，不使用此配置。

| 字段 | 类型 / 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `servers` | `Vec<String>` | 必填 | 上游 DNS 列表，格式 `ip` 或 `ip:port`（默认端口 `53`） |
| `timeout_ms` | `u64` | `2000` | 单次查询超时（毫秒） |
| `cache_ttl_secs` | `u64` | `60` | 响应未给出 TTL 时使用的缓存秒数 |
| `strategy` | `String` | `"prefer_ipv4"` | `"prefer_ipv4"`、`"prefer_ipv6"`、`"dualstack"`、`"ipv4_only"`、`"ipv6_only"` |

```toml
[egress.dns.resolver]
servers = ["1.1.1.1:53", "8.8.8.8:53"]
strategy = "prefer_ipv4"

[egress.escapers.direct_internet]
type = "direct"
resolver = "resolver"
```

相关文档：[出站代理入门实操](../guides/egress-proxy.md) · [Agent 出口边界评审](../guides/agent-egress.md) · [Egress 状态码与阶段手册](egress-stages-and-reason-codes.md) · [Egress 排障手册](../runbook-egress-troubleshooting.md)。
