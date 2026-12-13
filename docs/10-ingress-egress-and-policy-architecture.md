# 10. Ingress / Egress 双域对称架构与 `ferry-policy` 策略引擎设计

在完成 MVP 落地与工程实践复盘后，Ferry 确立了 **「共享内核层 + Ingress/Egress 双域严格对称 + 独立 `ferry-policy`（代码仓定名为 `crates/ferry-router`）泛型策略匹配引擎 + 独立 `ferry-ratelimit` 限流引擎」** 的演进架构。

---

## 1. 为什么显式拆分 Ingress 与 Egress？

在同一个网关项目中，入站（Reverse Proxy / CDN / API Gateway）与出站（Forward Proxy / 企业出口 / AI 出口网关）虽然共享底层网络、表达式、限流与可观测能力，但其**信任边界、攻击模型、协议形态和路由语义完全相反**：

| 对比维度 | **Ingress（入站：外 → 内）** | **Egress（出站：内 → 外）** |
| :--- | :--- | :--- |
| **安全模型** | **防外攻内**：WAF、CC 防护、IP 黑名单、`ferry-fw`、真实客户端 IP 还原（TOA / PROXY Protocol / 租户 `trusted_proxies` XFF） | **防内泄外 & 控出口**：**Anti-SSRF（DNS 解析后拦截私网 / 回环 / 云元数据 `169.254.169.254`）**、目标域名白名单/黑名单、出向 DLP（ICAP/ExtProc）、TLS 免解密白名单 |
| **入口协议** | HTTP/1.1、HTTP/2、HTTP/3、TLS 终结（SNI / `ssl_reject_handshake` / Keyless）、单端口协议复用 | **HTTP `CONNECT` 隧道**、明文 HTTP 正向代理、SOCKS5、TPROXY 透明代理、三方/AI API 出口代理 |
| **匹配维度** | `Tenant (Host/VIP)` + `Path` + `Header` + Condition DSL | **目标域名后缀（`*.openai.com`）+ 目标端口 + 来源身份（`auth.user` / `client_ip`）** + Condition DSL（`dst.host`/`dst.port`） |
| **后端抽象** | **`ferry-upstream`**：`UpstreamPool`（两级 GSLB/SubCluster + `BLACKHOLE`）、`StaticFsUpstream`、`DirectResponse` | **`ferry-escaper`**：`Direct`（支持源 IP `bind_ip` 出口池）、`ProxyChain`（多跳上级 `CONNECT` 级联）、`Deny` |
| **限流与观测** | 按 `client_ip` / `tenant` 防刷 + `limit_rate` 控下行带宽；Dashboard `/ingress` 独立视图 | 按调用方 / 目标域名 / AI Token 控成本；监控 `ferry_egress_ssrf_blocked_total`；Dashboard `/egress` 独立视图 |

---

## 2. 双域对称的 Crate 分层架构

```mermaid
flowchart TB
    subgraph Orchestrator["Unified Runtime Orchestrator"]
        Proxy["ferry-proxy\n(FerryEngine + Dual ArcSwap Hot Reload + Dual-Page Admin UI /ingress & /egress)"]
    end

    subgraph IngressDomain["Ingress Domain (Reverse Proxy / CDN)"]
        Ingress["ferry-ingress\n(IngressServer + Tenant/Route + Pipeline + Mirror)"]
        Upstream["ferry-upstream\n(UpstreamPool GSLB/BLACKHOLE + StaticFs + DirectResponse)"]
        Ingress --> Upstream
    end

    subgraph EgressDomain["Egress Domain (Forward Proxy / Anti-SSRF)"]
        Egress["ferry-egress\n(EgressServer + HTTP CONNECT + Proxy-Auth + Target ACL)"]
        Escaper["ferry-escaper\n(Direct bind_ip + ProxyChain + Deny + Anti-SSRF DNS Check)"]
        Egress --> Escaper
    end

    subgraph SharedCore["Shared Core Crates (Zero Business Coupling)"]
        Policy["ferry-policy\n(DomainMatcher Trie + PathRouter Radix + CidrMatcher Trie + PolicyEngine + MatchTrace)"]
        Expr["ferry-expr\n(Condition DSL AST: req.*, dst.*, traffic.direction)"]
        RL["ferry-ratelimit\n(TokenBucket + GCRA + SlidingWindow + RAII ConnLimiter + BandwidthLimiter)"]
        Plugin["ferry-plugin\n(HttpPlugin Pipeline: ip_acl / rate_limit / auth / headers / tag / audit_log)"]
        Transport["ferry-transport\n(PROXY Protocol + RealIP + Rustls SNI / ssl_reject_handshake)"]
        Config["ferry-config\n(Declarative [ingress.*] & [egress.*] Schema + Preflight Validator)"]
        Core["ferry-core\n(RequestContext + TrafficDirection + 15m RingBuffer Metrics)"]
    end

    Proxy --> Ingress
    Proxy --> Egress
    Ingress --> Policy
    Ingress --> Plugin
    Ingress --> Transport
    Egress --> Policy
    Egress --> Plugin
    Transport --> Policy
    Plugin --> Policy
    Plugin --> RL
    Policy --> Expr
    Expr --> Core
```

---

## 3. `ferry-policy`：纯泛型高性能索引与策略匹配引擎

### 3.1 为什么要独立成 Crate？
随着路由、多租户域名、出站拦截列表与 IP 黑白名单规模从几十条增长到 **10 万级（CDN / 企业出站安全场景）**，各模块各自维护 `Vec` 线性扫描会出现三大痛点：
1. **重复造轮子**：`ferry-ingress`（Host/Path）、`ferry-egress`（目标域名）、`ferry-transport`（SNI 通配证书）、`ferry-plugin`（IP CIDR）各自重复实现匹配逻辑。
2. **O(N) 性能退化**：万级域名/IP 规则下逐条遍历直接推高 P99 尾延迟。
3. **排障黑盒**：路由/策略模拟器仅能看到最终结果，难以解释“为什么高优先级规则 A 未命中而落到了规则 B”。

### 3.2 严格架构边界（防过度设计铁律）
- `ferry-policy` **零网络 I/O、零 `tokio`/`hyper` 依赖、零业务类型耦合**（不知道什么是 `Upstream`、`EgressEscaper` 或 `HttpPlugin`）。
- 全部核心结构均为**纯泛型只读索引容器**，在 `ArcSwap` 热重载构建期一次性编译为不可变数据结构，运行期纯无锁只读查询；极易做单元测试、性能基准测试与 `cargo-fuzz` 模糊测试。

### 3.3 四大核心组件设计

| 组件 | 底层数据结构 | 时间复杂度 | 复用场景 |
| :--- | :--- | :---: | :--- |
| **`DomainMatcher<T>`** | **反转标签后缀 Trie**<br>（`api.openai.com` → `com → openai → api`；支持精确、`*.domain.com`、`*`） | `O(标签深度)`<br>（通常 2~5 步，与域名总数无关） | Ingress Host/Tenant 路由、Egress 目标域名 Allow/Deny、TLS SNI 证书查找 |
| **`PathRouter<T>`** | **压缩前缀树（Radix Tree）**<br>（支持精确匹配、最长前缀匹配、预留参数路由 `/v1/users/{id}`） | `O(路径长度)` | Ingress URL 路径路由、缓存与 WAF 路径规则分发 |
| **`CidrMatcher<T>`** | **IPv4/IPv6 基数前缀树（Binary Radix Trie）**<br>（支持最长前缀匹配 LPM） | `O(32)` / `O(128)` | `ip_acl`、`trusted_proxies`、VIP 租户映射、WAF 大规模 IP 黑名单 |
| **`PolicyEngine<T>`** | **BFE 风格两级决策引擎**<br>（Stage 1 索引召回候选集 → Stage 2 按优先级求值 `ferry-expr` Condition DSL） | 亚微秒 ~ 微秒级 | Ingress 高级路由、Egress 策略匹配、合规审计预过滤（Pre-Filter） |

### 3.4 统一可解释性：`MatchTrace`
每次模拟（`ferry-ctl simulate` / Dashboard `/api/ingress/simulate` & `/api/egress/simulate`）可选开启 Trace 模式，返回结构化的逐条求值轨迹：

```json
{
  "matched": true,
  "selected": "commerce_api_canary",
  "trace": [
    { "rule": "health", "priority": 100, "outcome": "skipped", "reason": "path_exact_mismatch" },
    { "rule": "commerce_api_canary", "priority": 50, "outcome": "matched", "reason": "host+prefix+condition_true" }
  ]
}
```

---

## 4. `ferry-ratelimit`：独立限流与带宽整形引擎

为支持在 Ingress 路由、Egress 三方 API 控量、L4 连接防护与 AI Token 计费限流间复用，限流能力已独立为 `crates/ferry-ratelimit`：
- **三算法统一抽象**：`TokenBucket`（支持按成本 `check_n(key, cost)` 扣减，天然适配 AI Token 限流）、`Gcra`（漏桶算法，对标 Nginx `limit_req`，支持 `nodelay` 与平滑延迟整形）、`SlidingWindow`（加权双窗口计数器，消除窗口边界 2x 突发毛刺）。
- **防 DDoS OOM 保护**：强制 `max_entries` 上限与 `entry_ttl` 过期淘汰，防止海量伪造 IP 耗尽内存。
- **RAII 并发连接限制（`ConnLimiter` + `ConnGuard`）**：基于 Rust `Drop` 自动归还活跃连接计数，断连或异常零泄漏。
- **连接级带宽整形（`BandwidthLimiter`）**：对标 Nginx `limit_rate` + `limit_rate_after`，支持前 N 字节满速、超出后平滑限速。
- **标准响应头**：自动输出 `X-RateLimit-Limit` / `X-RateLimit-Remaining` / `X-RateLimit-Reset` 与 429 `Retry-After`。

---

## 5. 统一双域配置、`/ping` 探活与双页面 Dashboard

1. **声明式双域配置（TOML）**：
   - 支持显式 `[ingress.listeners/tenants/upstreams/routes]` + `[egress.listeners/escapers/policies]` + 共享 `[plugins.*]`，可单开 Ingress、单开 Egress 或同进程双开，同时向后兼容单机扁平写法。
   - 统一约定 `/ping` 作为全局健康探活路径（代理入口、上游探活、Admin 端口、`ferry-ctl ping` 与容器 `HEALTHCHECK` 保持完全一致）。
2. **双页面内嵌观测台（零外部依赖）**：
   - **`/ingress`**：入站 KPI、Active Routes、Upstreams & GSLB（含 `BLACKHOLE` 与实例健康状态）、Ingress Route Simulator 与入站事件流。
   - **`/egress`**：出站 KPI（含 `Anti-SSRF Blocked` 计数）、Egress Policies & Anti-SSRF 开关、Listeners & Escapers（`direct` / `proxy_chain` / `deny`）、Egress Policy & Anti-SSRF Simulator 与出站事件流。
3. **容器运行与双架构构建**：
   - 基于 `rust:1-bookworm` + `musl-tools` 静态编译 `x86_64-unknown-linux-musl` 与 `aarch64-unknown-linux-musl`，运行镜像采用极简 **`airdb/rustbox`**，内建 `ferry-ctl ping` 探针，零 `curl`、零外部 Nginx 依赖。
