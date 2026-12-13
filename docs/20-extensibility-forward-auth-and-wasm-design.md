# 20. 扩展性架构取舍与演进规范：三层扩展梯队、`ForwardAuth` 与受控轻量 Wasm 沙箱

**核心结论**：Ferry **不照搬** Cloudflare Workers 式的重型边缘 Serverless 算力平台路线，也不在默认静态二进制中强绑重型 Wasm JIT 编译器；而是建立**“原生预编译 DSL 与插件 → 进程外 `ForwardAuth` / `ICAP` / `ExtProc` → 可选编译的零 JIT 轻量 Wasm 纯计算沙箱”**三层扩展梯队，在保住单二进制极简体积、`musl` 100% 静态可移植性与微秒级热路径延迟的前提下，按需满足企业私有定制扩展诉求。

> [!IMPORTANT]
> **当前落地状态（截至 `v0.2.0-alpha.1`）**：
> - **已落地可用**：**第一层（原生 Rust 14 类 `HttpPlugin` + `ferry-expr` 预编译 Condition DSL）** 与 **第二层中的 `ICAP REQMOD` 外审引擎**。
> - **规划路线图**：第二层中的轻量 HTTP **`ForwardAuth` 插件**（规划于 `v0.2.x`）与第三层可选编译的 **`crates/ferry-wasm` 受控沙箱**（规划于 `v0.3+`）为本文档固化的架构演进规范，排在 [RFC 19](19-workstation-egress-socks5-process-and-mitm-dlp.md) 的 `:1080` SOCKS5 与本机进程归属识别之后实施。

---

## 1. 先区分两种截然不同的“支持 Wasm”

业界讨论“网关像 Cloudflare 一样支持 Wasm”时，往往将两个层级完全不同的系统混为一谈：

| 对比维度 | 形态 A：边缘 Serverless 算力平台 | 形态 B：网关生命周期插件沙箱 | Ferry 的架构取舍 |
| :--- | :--- | :--- | :--- |
| **代表实现** | Cloudflare Workers（`workerd` / V8 Isolate） | Envoy / Higress `proxy-wasm`、APISIX Wasm | **拒绝形态 A；对形态 B 采取“克制裁剪 + 可选编译”** |
| **核心目标** | 在公有云边缘节点直接运行租户完整的 JS/TS/Wasm 业务后端，配套 KV / D1 / Durable Objects | 在反向/正向代理的请求与响应钩子（`HttpPlugin`）内执行一小段自定义鉴权、私有验签或报文小改写 | Ferry 的核心定位是**高性能双域边缘网关与 AI/出站安全代理（AGW）**，而非公有云通用 FaaS 平台 |
| **二进制与运行时开销** | 百 MB 级运行时（V8 + C++ 依赖链），冷启动与内存基线高 | 取决于引擎：JIT 引擎增加 `15~30MB`，轻量字节码解释器增加 `< 1MB` | 默认构建保持零 Wasm 负担（几 MB 纯静态二进制，适配 `airdb/rustbox`）；未来仅通过可选 Cargo Feature 引入轻量沙箱 |

---

## 2. 为什么不在当前阶段盲目引入重型 Wasm？（四大生产陷阱）

在高性能 Rust 网关（如 Pingora / Envoy 生态）的生产实践中，过早或无差别引入 Wasm 会踩中四个明确的工程陷阱：

### 2.1 跨沙箱线性内存拷贝税（Host ↔ Guest Serialization Tax）
- Ferry 原生 Rust `HttpPlugin` 直接在进程内操作 `&mut RequestContext` 引用与零拷贝 `Bytes` 切片，执行整条路由匹配与插件管线仅需 **`0.02 ~ 0.05 ms`**。
- Wasm 的安全隔离建立在独立的线性内存之上：每次在 Wasm 插件内读取请求头、修改响应头，尤其是扫描数十 KB 的 AI Prompt JSON 请求体时，都必须在宿主内存与 Wasm 实例内存之间执行序列化与双向 `memcpy`。在 Body 密集型场景（如 DLP 脱敏、WAF 检测）下，Wasm 插件延迟通常比原生 Rust 慢 **5x ~ 20x**。

### 2.2 静态 `musl` 移植性与容器安全加固冲突
- 主流高性能 Wasm JIT 运行时（如带 Cranelift 编译器的 `wasmtime`）不仅显著拉长编译时间、使单二进制体积膨胀 **`15 ~ 30 MB`**，其运行期 JIT 机器码生成还依赖 `mmap(PROT_EXEC)` 可执行内存页。
- 在开启严格 `seccomp` / `W^X`（写与执行互斥）加固的高安全容器，或 `x86_64/aarch64-unknown-linux-musl` 纯静态链接环境下，重型 JIT 引擎极易引发信号栈与平台兼容性故障。

### 2.3 沙箱内异步网络 I/O 割裂且极难排障
- Wasm 沙箱本身不允许直接打开底层 TCP Socket。一旦业务方希望在插件里“查一下 Redis 会话”或“调一下内部权限中心 HTTP 接口”，就必须依赖宿主暴露复杂的异步回调状态机（这也是传统 `proxy-wasm` 编写门槛高、线上死锁与内存泄漏频发的主因）。

### 2.4 90% 的扩展诉求用现有机制更快、更可验证
- **复杂路由、灰度分流、头部增删改**：由预编译 **Condition DSL (`crates/ferry-expr`)** + 原生 `headers` / `rewrite` / `redirect` / `tag` 插件零拷贝完成，且 `ferry -c ferry.toml --test` 能在上线前静态拦截语法与字段错误（Wasm 二进制对配置预检而言是黑盒）。
- **跨语言业务鉴权与 Python AI 护栏模型**：Python 大模型护栏或复杂数据库查询本来就装不进轻量 Wasm 沙箱，通过进程外 HTTP **`ForwardAuth`**、**`ICAP`** 或 **gRPC `ExtProc`** 对接，业务团队可用任意熟悉语言开发独立微服务，网关数据面保持 100% 故障隔离。

---

## 3. Ferry 的三层扩展梯队架构（何时用哪一层？）

```mermaid
flowchart LR
    REQ["进入请求 (Ingress / Egress)"] --> T1["Tier 1: 原生 Rust 插件 + Condition DSL\n(< 1us · 90% 流量治理与标准安全)"]
    T1 -->|"需外部鉴权 / AI 模型审查"| T2["Tier 2: 进程外协议扩展\n(ForwardAuth / ICAP / gRPC ExtProc · 1~10ms)"]
    T1 -->|"纯内存私有算法 / 零网络 IO"| T3["Tier 3: 受控轻量 Wasm 沙箱\n(crates/ferry-wasm 可选特性 · 10~100us)"]
    T2 --> UP["上游源站 / 出站 Escaper"]
    T3 --> UP
```

| 扩展层级 | 覆盖场景比例 | 典型延迟开销 | 最适合解决什么问题 | 工程机制与故障边界 |
| :--- | :---: | :---: | :--- | :--- |
| **Tier 1：原生 Rust 插件 + Condition DSL** | **~90%** | `< 1 µs` | 多租户/跨国路由、mTLS CN 授权、IP ACL、QPS/TPM 限流、OWASP WAF、标准正则/校验位 Prompt DLP、压缩与缓存 | 零拷贝、零锁、`ferry --test` 100% 静态预检 |
| **Tier 2：进程外标准协议（`ForwardAuth` / `ICAP` / `ExtProc`）** | **~8%** | `1 ~ 10 ms`（内网） | 对接企业既有 SSO/IAM 权限中心、查 Redis/DB 的动态风控、Python AI 内容安全大模型、商业防毒/DLP | 独立进程伸缩，崩溃不伤网关；支持超时熔断与 `fail_open \| fail_closed` |
| **Tier 3：受控轻量 Wasm 插件（`crates/ferry-wasm`）** | **~2%** | `10 ~ 100 µs` | **纯 CPU 计算、无外部网络 I/O、强业务私有**且不宜进主干代码的逻辑（如老系统私有防重放签名算法、专有二进制头编解码、特定 JSON 字段裁剪），需随配置热下发 | `--features wasm` 可选编译；严格限制内存（如 `4 MiB`）与 CPU 步数（`Fuel`） |

---

## 4. 短期高性价比首选：`ForwardAuth` 外部鉴权插件规范（`v0.2.x`）

相比需要专门工具链编译的 Wasm，不到 200 行纯 Rust 代码的 **`category = "forward_auth"`**（对标 Nginx `auth_request` 与 Traefik `ForwardAuth`）能以 **1/10 的复杂度** 解决 80% 的企业自定义扩展需求：

### 4.1 工作流与防伪造身份头保证
1. **请求头轻量转发**：收到匹配请求后，Ferry 复用全局 `HttpKeepAlivePool`（支持 HTTP 与 HTTPS/mTLS）向内部鉴权服务 `uri` 发送无请求体的子请求，携带原始方法、URI、客户端真实 IP、`JA4` 指纹、`X-Ferry-Client-Cert-Cn` 及白名单指定的 `forward_request_headers`（如 `Authorization`、`Cookie`）。
2. **前置清洗防伪造**：在等待鉴权响应前，**先无条件剥离**客户端请求中与 `copy_response_headers` 同名的所有请求头（如 `X-Auth-User`、`X-Auth-Scopes`），杜绝外部伪造。
3. **裁决与微缓存**：
   - 鉴权服务返回 **`2xx`**：将鉴权响应中的 `copy_response_headers` 注入回源请求（同时可映射至 `ctx.auth_user` / `ctx.auth_groups` 供后续插件或审计链使用），继续转发上游；支持可选短 TTL 内存缓存（如 `cache_ttl_secs = 10`，按 `Authorization` SHA-256 摘要做键）将高频调用开销降至 `0 µs`。
   - 鉴权服务返回 **`401` / `403` / `302`**：直接将该状态码与指定响应头（如 `WWW-Authenticate`、`Location`）短路返回给客户端，黑匣子记录标准化原因码 `ING_FORWARD_AUTH_DENIED`。
   - 鉴权服务**超时或不可达**：按 `fail_mode = "closed" | "open"`（`Wartime`/`Lockdown` 战时态势强制收敛为 `closed`）返回 `503 ING_FORWARD_AUTH_ERR` 或告警放行，并在 `Server-Timing` 中独立打点 `plugin_forward_auth;dur=...`。

### 4.2 规划配置形态
```toml
[plugins.corp_iam_auth]
category = "forward_auth"
uri = "http://127.0.0.1:9001/internal/verify"
timeout_ms = 500
fail_mode = "closed"                                    # "closed" (默认安全优先) | "open"
forward_request_headers = ["authorization", "cookie", "x-api-key"]
copy_response_headers = ["x-auth-user", "x-auth-groups", "x-tenant-plan"]
cache_ttl_secs = 5                                      # 0 = 不缓存；>0 按凭据哈希做微缓存
```

---

## 5. 中长期受控 Wasm 沙箱的四大工程红线（`crates/ferry-wasm`，`v0.3+`）

当 Ferry 进入多团队共享网关阶段、确需引入 Tier 3 Wasm 插件槽位时，必须严格遵守以下四条架构红线：

1. **红线一：Cargo Feature 可选门控（`--features wasm`）**
   - Wasm 运行时独立封装于 `crates/ferry-wasm`，主二进制默认 Feature **不开启**，确保标准发行版与本机轻量守护模式永远保持极小二进制体积和极速编译。
2. **红线二：零 JIT 字节码解释器优先（`wasmi`）或纯 AOT 预编译**
   - 优先选用 100% 纯安全 Rust、零 JIT、零 `mmap(PROT_EXEC)` 依赖的寄存器式解释器 **`wasmi`**（二进制增量 `< 1MB`，与 `x86_64/aarch64-unknown-linux-musl` 及 `airdb/rustbox` 100% 兼容，执行数百行自定义 HMAC 验签或 Header 变换仅需数十微秒）；
   - 若未来确有重计算需求，仅允许在构建流水线离线预编译为签名 `.cwasm` AOT 产物，严禁在线上边缘数据面进程内挂载完整的 Cranelift JIT 编译器。
3. **红线三：摒弃 C 指针风格的 `proxy-wasm`，采用极简 WIT 纯函数接口**
   - 不背负 Envoy `proxy-wasm` 复杂的异步流与共享队列历史包袱；
   - 基于 WebAssembly Component Model（WIT）仅暴露与 `HttpPlugin` 一一对应的**无网络 I/O 纯同步计算钩子**（读取请求元数据/Headers/有界小 Body 切片 → 返回 `Continue(HeaderMutations)` 或 `ShortCircuit(status, headers, body)`）。凡需访问外部网络的逻辑一律走 Tier 2 `ForwardAuth` / `ExtProc`。
4. **红线四：强制 CPU 步数（`Fuel`）与内存硬顶双熔断 + 全链路可观测**
   - 每次调用强制注入 `max_fuel`（默认对应 `~1ms` CPU 预算）与实例线性内存上限 `max_memory_bytes`（默认 `4 MiB`）；
   - 一旦第三方 `.wasm` 插件出现死循环、`unreachable` panic 或内存越界，沙箱在微秒级立即终止该实例，按 `fail_mode`（`closed` 返回 `500 ING_WASM_TRAP` / `503 ING_WASM_FUEL_EXHAUSTED`，或 `open` 跳过并告警）保护主进程 **5 万并发长连接零受影响**；
   - 每次 Wasm 插件执行的精确耗时与消耗 Fuel 自动写入 `Server-Timing`（`plugin_wasm_<name>;dur=...`）与 `:9090` `FlightRecorder` 黑匣子。

---

## 6. 演进优先级路线图

| 优先级顺序 | 模块 / 子系统 | 解决的核心痛点 | 状态 |
| :---: | :--- | :--- | :--- |
| **1（当前最高）** | [RFC 19](19-workstation-egress-socks5-process-and-mitm-dlp.md)：`:1080` SOCKS5 + `protocol = "auto"` + 本机进程归属 `Cursor(4182)` | 将工作站与本地 AI Agent 出站流量覆盖率提至 98%+，看清是哪个本机进程在外发数据 | `v0.2.0` 待实现 |
| **2** | `TaskStage` 顶层 8 阶段枚举与连接关闭方向细化（对标 `g3proxy`/`g3tiles`） | 在黑匣子与指标中直接区分 `ClosedByClient` vs `ClosedByUpstream` 及父代理（Peer）错误 | `v0.2.x` 待实现 |
| **3** | Tier 2：`category = "forward_auth"` 外部 HTTP 鉴权插件 | 零工具链门槛对接企业任意语言的内部 SSO、动态权限与风控服务 | `v0.2.x` 规划 |
| **4** | Tier 3：`crates/ferry-wasm`（`--features wasm` + `wasmi` + `Fuel` 双熔断） | 多团队共享网关下的私有验签算法、专有协议头变换与 `.wasm` 热下发安全隔离 | `v0.3+` 规划 |

相关文档：[数据面核心设计（RFC 03）](03-data-plane-design.md) · [合规与外置审查架构（RFC 09）](09-compliance-and-audit.md) · [公共底座与插件目录参考](reference/config-and-dsl.md)。
