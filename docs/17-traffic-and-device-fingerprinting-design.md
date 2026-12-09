# 17. 多维流量与设备指纹治理架构设计（`crates/ferry-fingerprint`）

> **核心目标**：在不引入任何 C 语言抓包库（无 `libpcap`、无 `OpenSSL` FFI 依赖）且不破坏 `Rustls` 内存安全的前提下，将跨层被动流量指纹提取与设备伪装识别沉淀为独立基础设施 Crate **`crates/ferry-fingerprint`**。同时赋能 **Ingress 入站域**（反爬虫、分布式代理池限流、域前置检测、蜜罐引流、上游风控透传）与 **Egress 出站域 / L4 代理**（**零 MITM 解密**旁路嗅探 `HTTPS CONNECT` 隧道首包明文 `ClientHello`，审计内部 AI Agent / 容器真实 TLS 指纹并揪出非授权脚本或恶意 C2 外联）。

---

## 1. 为什么单独拆分 `crates/ferry-fingerprint`（而非塞入 `ferry-ssl`）？

在现代攻防对抗中，单靠 IP 黑名单和 `User-Agent` 早已失效：分布式秒拨住宅代理池可以每秒切换源 IP，一行代码即可伪造任意浏览器 `User-Agent`。真正的强身份特征分布在 **TLS 握手层 + HTTP 协议栈层 + 跨层自洽性** 三个维度：

| 维度 | 提取信号 | 抗伪造能力与典型应用场景 | 为什么不能只放在 `ferry-ssl`？ |
| :--- | :--- | :--- | :--- |
| **TLS 握手层 (`JA3` / `JA4`)** | TLS Record 首包 `ClientHello`：版本、密码套件、原始扩展列表与顺序、GREASE、椭圆曲线 (`supported_groups`)、签名算法、ALPN、SNI 类型 | **极高**：由客户端底层 TLS 库（BoringSSL / NSS / SecureTransport / OpenSSL / Go crypto/tls / Rustls）编译期决定，普通改 Header 脚本无法伪造 | **Egress `:3128` 并不终结 TLS**，但 `CONNECT` 隧道首包 `ClientHello` 是明文的，同样需要复用该解析器做被动指纹审计 |
| **HTTP 协议层 (`JA4H`)** | HTTP 方法、版本、Cookie/Referer 存在性、`Accept-Language`、**原始 Header 键排列顺序** | **高**：即使网关前有 CDN/ALB 卸载了 TLS（网关只收到明文 HTTP），依然能靠 Header 排列顺序区分 Chrome、Safari、curl、Python、Go | 纯明文 HTTP 流量根本不经过 SSL/TLS 模块 |
| **设备画像与跨层伪装检测** | `User-Agent` vs `Sec-Ch-Ua*` vs `Sec-Fetch-*` vs `JA4` ALPN/GREASE vs `SNI`/`Host` 一致性 | **极高**：直接识别“顶着 Chrome UA 的 Python/Go 爬虫”以及“TLS SNI 与 HTTP Host 不一致的域前置（Domain Fronting）逃逸” | 需要同时融合 TLS 特征与 L7 HTTP 语义 |

---

## 2. Workspace 无环依赖分层（DAG）

`ferry-fingerprint` 位于 `ferry-core` 之上、双域服务器与策略模块之下，**零新增外部第三方依赖**（`JA4` / `JA4H` 复用工作区已有的 `sha2`，`JA3` 采用 Crate 内置的 60 行纯安全 Rust RFC 1321 `md5` 实现）：

```mermaid
flowchart TD
    CORE["ferry-core<br/>ClientInfo.fingerprint: FingerprintInfo"] --> FP["crates/ferry-fingerprint<br/>ClientHelloPeeker · JA3/JA4 · JA4H · SpoofDetector · FpStatsHub"]
    FP --> EXPR["ferry-expr<br/>Condition DSL: fp.ja4 / fp.ua_mismatch / fp.family ..."]
    FP --> RL["ferry-ratelimit / ferry-plugin<br/>FingerprintPlugin · key = 'ja4' 限流"]
    FP --> WAF["ferry-waf<br/>伪装客户端异常加分 & 战时态势自动封禁"]
    FP --> ING["ferry-ingress<br/>PreTls PrefixedStream 零拷贝嗅探 + X-Ferry-Fp-* 回源注入"]
    FP --> EGR["ferry-egress & ferry-conn<br/>HTTPS CONNECT 首包明文 ClientHello 旁路提取"]
    FP --> OBS["ferry-trace & ferry-audit<br/>黑匣子 Trace / Live Tap / WORM 审计链指纹留痕"]
```

---

## 3. 核心算法与零拷贝嗅探机制

### 3.1 为什么不能依赖 `rustls::server::ClientHello`？
`rustls` 的 `ResolvesServerCert::resolve(ClientHello)` 回调经过了内部预过滤：**丢弃了未知扩展与原始扩展排列顺序、剥离了 RFC 8701 GREASE 值（`0x0a0a`, `0x1a1a`...）、且未暴露 `ec_point_formats`**。若用 `rustls` 回调拼凑，算出的哈希与业界标准 `JA3` / `JA4` 完全对不上。

### 3.2 `PrefixedStream` 首包零拷贝嗅探（Ingress TLS & Egress `CONNECT` 通用）
1. **Ingress TLS (`:8443`)**：
   - `TcpStream` 完成 `accept()` 后、进入 `tokio_rustls::TlsAcceptor::accept()` 前，通过 `peek_tls_client_hello(&mut stream, timeout)` 读取首条 TLS Record（`ContentType == 0x16 Handshake` 且 `HandshakeType == 0x01 ClientHello`，单包上限 `16KB`，若首字节非 `0x16` 立即原样放行绝不阻塞）。
   - 纯切片零拷贝解析出 `RawClientHello`，微秒级计算出标准 `JA3` 与 `JA4`。
   - 将已读取的缓冲字节包装进 `PrefixedStream { prefix: Bytes, inner: TcpStream }` 交给 `Rustls`——**既无需内核 `MSG_PEEK` 重复拷贝，也对 `Rustls` 握手 100% 透明**。
2. **Egress `HTTPS CONNECT` (`:3128`) & L4 TCP 流**：
   - **无需生成假证书做 MITM 解密**！当 `CONNECT` 返回 `200 OK` 进入双向隧道转发时，仅检查客户端发出的**第一块字节**：若以 `0x16 0x03` 开头，旁路调用同一个 `parse_tls_client_hello(buf)` 提取出网进程的 `JA3`、`JA4` 与明文 `SNI`，实时写入 `ConnRegistry`、`FlightRecorder` 与 `ferry-audit` 离境审计日志，随后整个隧道继续走全速零开销转发。

### 3.3 四类核心指纹与检测规范

#### （1）`JA4`（现代抗随机化主力指纹，FoxIO 规范）
格式：**`{a}_{b}_{c}`**（例如 `t13d1516h2_8daaf6152771_e5627efa2ab1`）
- **`a` 段（10 字符明文特征，人眼直读）**：
  - `proto`：`t`（TCP TLS） / `q`（QUIC）
  - `version`：若存在 `supported_versions (0x002b)` 扩展取最高非 GREASE 版本，否则取 `ClientHello.legacy_version`（`0x0304`→`13`, `0x0303`→`12`, `0x0302`→`11`, `0x0301`→`10`）
  - `sni`：`d`（携带域名 SNI） / `i`（未带 SNI 或直连 IP 扫源探测！）
  - `cipher_count`：2 位十进制非 GREASE 密码套件数（上限 `99`）
  - `ext_count`：2 位十进制非 GREASE 扩展数（上限 `99`）
  - `alpn`：首个 ALPN 协议的首尾两个 ASCII 字符（如 `http/1.1`→`h1`，`h2`→`h2`，无 ALPN→`00`）
- **`b` 段（12 字符截断 SHA-256）**：非 GREASE 密码套件按升序排序后的 4 位小写十六进制逗号拼接串的 `SHA256[..12]`。
- **`c` 段（12 字符截断 SHA-256）**：非 GREASE **且剔除 SNI (`0x0000`) 与 ALPN (`0x0010`)** 的扩展 ID 按升序排序，后接 `_` 与**保持原始顺序**的 `signature_algorithms (0x000d)` 列表的 `SHA256[..12]`。
  > **工程价值**：Chrome 110+ 默认每次握手随机打乱 TLS 扩展顺序导致 `JA3` 每次都变，而 `JA4` 对扩展做排序去噪并保留签名算法原始顺序，**同一浏览器 `JA4` 100% 恒定不变**！

#### （2）`JA3`（传统威胁情报兼容指纹）
格式：`MD5("{TLSVersion},{Ciphers},{Extensions},{EllipticCurves},{ECPointFormats}")`（十进制 `-` 分隔，剔除全部 RFC 8701 GREASE 值 `((v & 0x0f0f) == 0x0a0a)`），可直接对接现有公开恶意软件 / Botnet `JA3` 情报库。

#### （3）`JA4H`（HTTP 客户端协议栈指纹）
格式：**`{a}_{b}_{c}`**（例如 `ge11nn06enus_6795632f8239_000000000000`）
- **`a` 段**：`{method 前2字母小写}{HTTP版本 10/11/20}{带Cookie: c/n}{带Referer: r/n}{非Cookie/Referer头数量 2位}{Accept-Language 首语种4字符小写}`
- **`b` 段**：除 `Cookie` 和 `Referer` 外所有请求头名称**按原始到达顺序**小写逗号拼接后的 `SHA256[..12]`（无视代理改 IP / 改随机 UA）。
- **`c` 段**：`Cookie` 键名去重排序后的 `SHA256[..12]`（无 Cookie 则为 `000000000000`）。

#### （4）设备画像与跨层伪装矛盾检测（`DeviceClassifier` & `SpoofDetector`）

| 风险信号标识 (`anomaly_flags`) | 判定条件 | 典型攻击画像 |
| :--- | :--- | :--- |
| `ua_tls_mismatch` | `User-Agent` 声称是主流桌面/移动浏览器（`Chrome/`、`Firefox/`、`Safari/`、`Edg/`），但 TLS 握手**既无 GREASE 值、又无 `h2` ALPN、或椭圆曲线/扩展数 `< 6`**（典型 CLI / 脚本 TLS 栈特征） | Python `requests`/`httpx`、Go `net/http`、`curl`、Java 爬虫伪造浏览器 `User-Agent` 撞库或刷接口 |
| `sec_ch_mismatch` | 请求在 HTTPS 下声称 `Chrome/100+` 或 `Edg/100+`，但携带的 `Sec-Ch-Ua` 品牌矛盾，或完全缺失现代 Chromium 内核强制附带的 `Sec-Fetch-Mode` / `Sec-Fetch-Site` 头 | 低成本脚本只硬编码了一行 `User-Agent: Mozilla/5.0 ... Chrome/131.0`，漏补浏览器安全上下文头 |
| `domain_fronting` | TLS 握手层的 `SNI` 域名存在，且与 HTTP 请求头中的 `Host`（去掉端口后）大小写不敏感不一致 | **域前置（Domain Fronting）攻击**：借合法高信誉域名通过 TLS SNI 检查，内层 HTTP `Host` 偷渡访问受保护/未公开租户 |
| `direct_ip_tls` | `JA4` 的 `sni` 位为 `i`（HTTPS 握手未携带域名 SNI，直接扫源 IP 探测证书） | 全网自动化资产测绘扫描器（ZGrab2 / Masscan / Censys / 扫源爬虫） |

---

## 4. 配置规范、Condition DSL 与管线联动

### 4.1 `ferry.toml` 配置设计

```toml
# 1. 全局指纹采集、画像字典与回源透传配置
[fingerprint]
enabled = true
# Ingress 回源时自动向上游注入 X-Ferry-Fp-JA4 / JA3 / JA4H / Client / Anomaly 头
inject_upstream_headers = true
# Egress HTTPS CONNECT 隧道开启首包明文 ClientHello 旁路指纹提取（零解密）
egress_connect_sniff = true
# 自定义已知指纹标签映射（匹配命中后自动覆盖 client_family）
[fingerprint.known_ja4]
"t13d1516h2_8daaf6152771_e5627efa2ab1" = "chrome-verified"
"t13d190900_9dc949149365_97f8aa674fd9" = "cobalt-strike-beacon"

# 2. 路由/出站策略级指纹防护插件
[plugins.fp_guard]
category = "fingerprint"
mode = "block"                  # "block" | "audit_only"（audit_only 在 Wartime/Lockdown 战时自动提级为 block！）
deny_ja4 = ["t13d190900_9dc949149365_97f8aa674fd9"]
deny_ja3 = []
deny_families = []              # 例如 ["curl", "python"] 禁止脚本直调高敏页面
block_ua_mismatch = true        # 拦截顶着浏览器 UA 的脚本 TLS 栈
block_domain_fronting = true    # 拦截 TLS SNI != HTTP Host 域前置偷渡（返回 421 Misdirected Request）

# 3. 分布式代理池克星：按 JA4 指纹而非单 IP 限流！
[plugins.bot_ja4_limit]
category = "rate_limit"
key = "ja4"                     # 新增支持 "ja4" | "ja4h" | "client_ip+ja4"
algorithm = "gcra"
rps = 20.0
burst = 40
```

### 4.2 Condition DSL 原生变量扩展（`ferry-expr`）

在路由匹配（`[routes.*]`）、出站策略（`[egress.policies.*]`）、流量镜像（`mirror.condition`）及插件生效条件中直接开放 `fp.*` 命名空间：

- `fp.ja4`：当前连接/请求的 `JA4` 字符串（明文 HTTP 无 TLS 时为空串 `""`）
- `fp.ja3`：当前连接的 32 位 `JA3` MD5 字符串
- `fp.ja4h`：当前 HTTP 请求的 `JA4H` 字符串
- `fp.family`：识别出的客户端家族（`"chrome" | "firefox" | "safari" | "edge" | "curl" | "python" | "go" | "rust" | "java" | "node" | "bot" | "unknown"`）
- `fp.device`：设备形态（`"browser" | "mobile" | "cli" | "sdk" | "bot" | "unknown"`）
- `fp.ua_mismatch`：布尔值，是否存在 `User-Agent` 与底层 TLS / Client-Hints 跨层伪装矛盾
- `fp.domain_fronting`：布尔值，是否存在 TLS `SNI` 与 HTTP `Host` 不一致

**典型组合战术示例（静默诱捕伪装爬虫进蜜罐）**：
```toml
[routes.trap_spoofed_scrapers]
listener = "https_8443"
priority = 200
condition = 'fp.ua_mismatch == true'
plugins = ["deception_honeypot"]
upstream = "fake_backend"
```

---

## 5. 可观测性、控制面 API 与 CLI 工具链

1. **回源可信透传 Header（自动清洗客户端伪造同名头防注入！）**：
   - 在提取阶段先 `remove` 客户端自带的任何 `x-ferry-fp-*` 头，再写入网关实测值：
     - `X-Ferry-Fp-JA4`、`X-Ferry-Fp-JA3`、`X-Ferry-Fp-JA4H`、`X-Ferry-Fp-Family`、`X-Ferry-Fp-Anomaly`
2. **全链路黑匣子、长连接表与防篡改审计**：
   - `ferry-trace` `RequestTrace`、`ferry-conn` `LiveConnSnapshot`（`ferry-ctl conn ls`）以及 `ferry-audit` JSONL 均记录指纹摘要；
   - 标准化原因码：`ING_FP_BLOCKED`、`ING_FP_UA_MISMATCH`、`ING_FP_DOMAIN_FRONTING`、`EGR_FP_BLOCKED`。
3. **Admin `:9090` 统计接口与 Prometheus 指标**：
   - `GET /api/fingerprints/stats`：返回 Top 活跃 `JA4` / `JA4H` 聚合分布、各 `client_family` 占比及伪装异常拦截计数；
   - `/metrics` 新增：
     - `ferry_fp_inspected_total{layer="tls|http",direction="ingress|egress"}`
     - `ferry_fp_anomalies_total{kind="ua_tls_mismatch|sec_ch_mismatch|domain_fronting|direct_ip_tls"}`
     - `ferry_fp_blocked_total{reason="deny_list|ua_mismatch|domain_fronting|family"}`
4. **`ferry-ctl fp` 诊断子命令**：
   - `ferry-ctl fp stats --admin 127.0.0.1:9090`：查看线上实时客户端指纹家族分布、Top `JA4` 榜单与伪装拦截统计。

---

## 6. 分步实施清单

1. **Phase 1 — `crates/ferry-fingerprint` 核心引擎**：
   - 内置零依赖 RFC 1321 `md5`、TLS Record `ClientHello` 安全二进制解析器（完整处理 GREASE、扩展排序、签名算法、ALPN、SNI）、`JA3` & `JA4` 计算器、`PrefixedStream` 零拷贝回放流、`JA4H` HTTP 指纹计算器、`DeviceClassifier` & `SpoofDetector` 以及有界 `FpStatsHub`。
2. **Phase 2 — 核心上下文、Condition DSL、限流键与指纹插件**：
   - `ferry-core` 挂载 `FingerprintInfo`；`ferry-expr` 支持 `fp.*` 全套表达式变量；`ferry-plugin` 新增 `FingerprintPlugin`（含战时态势自动提级）并扩展 `RateLimitPlugin` 支持 `key = "ja4" | "ja4h" | "client_ip+ja4"`；`ferry-waf` 对跨层伪装请求联动加异常分。
3. **Phase 3 — Ingress / Egress 双域数据面与控制面收口**：
   - `ferry-ingress` TLS `accept` 接入 `PrefixedStream` 首包嗅探、HTTP 接入 `JA4H` + 清洗并注入 `X-Ferry-Fp-*`；
   - `ferry-egress` `HTTPS CONNECT` 隧道接入首包明文 `ClientHello` 旁路提取并联动 `ferry-conn` / `ferry-audit`；
   - Admin `:9090` 新增 `GET /api/fingerprints/stats` 与 Prometheus 指标，`ferry-ctl` 新增 `fp stats` 子命令，补齐单元与端到端集成测试。
