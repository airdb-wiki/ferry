# 07. 路由、条件引擎与高级流量治理设计

本文档深度吸收 **BFE（Baidu Front End）** 的超大规模多租户流量接入架构与 **Nginx** 的生产级流量控制语义，补齐 Ferry 在 **租户隔离、复杂条件匹配、多机房 GSLB 调度、过载保护与灰度治理** 方面的核心设计。

---

## 1. 多租户隔离域（Tenant / Product）模型（借鉴 BFE）

传统反向代理（如 Nginx、Pingap）通常按 `server / host` 平铺配置，在单机场景下简洁直观，但在多业务线/多租户集群中极易产生配置爆炸与相互影响。Ferry 引入轻量的 **`Tenant`（对标 BFE 的 `Product`）** 作为逻辑隔离边界：

- **Standalone 单机模式（零心智负担）**：若配置文件未显式声明 `tenants`，所有路由自动归属于内置隐式租户 `default`，用户完全无感。
- **Cluster 集群模式（强隔离边界）**：每个业务线/客户对应独立 `Tenant`，隔离以下六类资源与策略：
  1. **入口绑定**：独占的 Host 集合（精确/通配符域名）及可选 **VIP（目标 IP）** 绑定，解决无 SNI 裸 IP 流量归属问题。
  2. **路由与规则表**：租户独立的 Basic/Advanced 路由表，规则编译与发布互不影响。
  3. **可信客户端 IP 边界（借鉴 BFE `mod_trust_clientip`）**：不同租户前置的 CDN / 云 SLB / 专线网段不同，按租户配置独立的 `trusted_proxies`，防止 IP 伪造跨租户污染。
  4. **安全与配额**：独立的 WAF 策略、IP 黑白名单、限流配额与连接数上限（防 Noisy Neighbor）。
  5. **默认兜底策略**：租户级自定义错误页（403/404/502/503）与降级动作。
  6. **可观测性维度**：所有 Metrics、Access Logs 与 Trace 自动注入 `tenant` 标签，天然支持按租户分账与告警。

```text
Incoming Request
   │
   ▼
[Stage 1: Tenant Resolution]   ── Host (Exact -> Wildcard) + Listener/VIP 映射 -> Tenant ID
   │
   ▼
[Stage 2: Fast Route Table]    ── 租户内 Radix Tree (Method + Path Prefix/Exact) -> O(k) 命中
   │                                  ├── 命中简单路由 ──► 直接进入目标 Escaper/Cluster
   │                                  └── 命中条件路由组 (ADVANCED_MODE)
   ▼
[Stage 3: Condition Route Table] ── 按优先级顺序求值预编译 Condition AST -> 命中目标 Cluster / 染色 / 动作
   │
   ▼
[Stage 4: Default Fallback]    ── 租户默认后端或 404/自定义降级响应
```

---

## 2. 结构化条件表达式引擎（Condition DSL）与上下文变量

为了替代 Nginx 容易踩坑的 `if` 与脆弱的巨型正则，同时吸收 BFE `Condition` 引擎的高可读性与安全性，Ferry 设计统一的 **非图灵完备、预编译 Condition DSL**（归属 `ferry-expr` Crate）。

### 2.1 统一复用范围
同一套表达式引擎贯穿全系统，杜绝不同模块各发明一套语法：
- **高级路由匹配**（Header / Cookie / Query / CIDR / GeoIP / TLS 属性 / Tag 组合路由）
- **插件触发条件**（仅当满足条件时执行某插件，如对非静态资源启用 WAF 或认证）
- **流量染色与镜像条件**（灰度用户染色、按采样率镜像至压测环境）
- **WAF 轻量自定义规则**（快速阻断特定攻击特征）

### 2.2 语法示例与安全不变量

```text
# 典型灰度路由表达式
req.path_prefix("/api/v2/")
  && (req.header("X-Canary") == "true" || hash_mod(req.client_ip, 100) < 10)
  && !cidr_match(req.client_ip, "10.0.0.0/8")

# 典型防护与降级条件
req.method in ["POST", "PUT"]
  && req.header_absent("Authorization")
  && geo.country != "CN"
```

**核心安全不变量**：
1. **无循环、无递归、无副作用**：执行时间严格有界，彻底杜绝脚本死循环拖死 Worker 线程。
2. **加载期全量静态校验与预编译**：在 `ArcSwap` 热重载预检阶段完成词法/语法检查、变量类型校验、IP Radix / Aho-Corasick / 正则（线性时间引擎 `regex` Crate，杜绝 ReDoS）预编译，运行期零分配求值。
3. **只读上下文变量表（借鉴 Nginx `$var`）**：
   - 请求属性：`req.host`, `req.path`, `req.query["k"]`, `req.method`, `req.header["k"]`, `req.cookie["k"]`, `req.scheme`, `req.proto`, `req.content_length`, `req.client_ip`
   - 传输与 TLS：`conn.vip`, `conn.port`, `tls.sni`, `tls.version`, `tls.alpn`, `tls.ja3` / `tls.ja4`, `tls.client_cert_cn`
   - 富化上下文：`geo.country`, `geo.asn`, `tenant.id`, `route.tags`, `auth.user`, `auth.groups`
   - 响应与日志阶段扩展：`resp.status`, `upstream.addr`, `upstream.subcluster`, `upstream.ttfb_ms`, `cache.status`

---

## 3. 两级负载均衡、GSLB 调度与过载黑洞保护（借鉴 BFE）

当 Ferry 作为多机房接入网关或大规模回源集群时，平铺的 `targets` 列表不足以表达“跨地域/跨可用区容量调拨”与“雪崩隔离”。Ferry 将 `upstream_pool` Escaper 升级为 **两级调度模型（Cluster → SubCluster → Instance）**：

```mermaid
flowchart TB
    Req["Matched Request (Cluster: order-api)"] --> GSLB["L1: SubCluster / GSLB Scheduler"]
    GSLB -- "Weight 60% (Local IDC)" --> SC1["SubCluster: idc-bj-a\n(WRR / WLC / ConsistentHash)"]
    GSLB -- "Weight 35% (Backup IDC)" --> SC2["SubCluster: idc-sh-b\n(WRR / WLC / ConsistentHash)"]
    GSLB -- "Weight 5% (Overload Shedding)" --> BH["Virtual SubCluster: BLACKHOLE\n(Immediate 503 / Static Fallback)"]
    SC1 --> I1["Instance 10.1.0.1:8080"]
    SC1 --> I2["Instance 10.1.0.2:8080"]
    SC2 --> I3["Instance 10.2.0.1:8080"]
```

### 3.1 L1 层：SubCluster 与 GSLB 流量调拨
- **单机极简兼容**：若配置中仅填写扁平 `targets`，系统自动将其包装为单一默认 `SubCluster("default", weight=100)`，不增加单机用户任何配置负担。
- **跨机房调度策略**：
  - **显式权重分配（GSLB Weight）**：由本地配置或 `ferry-control` 动态下发各 SubCluster 权重（如北京 70% / 上海 30%），毫秒级切流无需改 DNS（规避 DNS TTL 缓存延迟）。
  - **就近优先 + 阈值溢出（Locality-Aware Spillover）**：优先将流量留在与当前边缘节点同 Zone/IDC 的 SubCluster；当本地健康实例占比低于阈值（如 `< 50%`）时，自动按比例平滑溢出至异地容灾 SubCluster。
- **过载黑洞保护（`BLACKHOLE` / Load Shedding，借鉴 BFE `GSLB_BLACKHOLE`）**：
  - 每个逻辑 `Cluster` 内置虚拟子集群 `BLACKHOLE`。
  - 支持**手动/控制面调权**（应急演练或已知后端容量不足时，将 20% 非核心流量直接导入黑洞）与**自动自适应泄载**（当队列积压或下游 5xx/超时率突破红线时，结合优先级丢弃低优请求），返回预设 `503 Service Unavailable` 或静态降级 JSON/页面，保护下游不发生级联雪崩。

### 3.2 L2 层：实例调度、慢启动与异常驱逐
- **调度算法**：平滑加权轮询（SWRR，同 Nginx）、加权最小连接（WLC）、P2C（Power of Two Choices，大集群低延迟优选）、一致性 Hash（Maglev / Ketama，支持按 `client_ip` / `req.header` / `req.path` 保持缓存亲和性）。
- **双轨健康检查**：
  - **主动探测（Active）**：HTTP/TCP/gRPC 周期探活，区分 `HEALTHY` / `UNHEALTHY` 状态机防抖（连续 N 次失败摘除，连续 M 次成功恢复）。
  - **被动驱逐（Passive Outlier Detection）**：实时统计单实例连续连接错误、5xx 比例与异常高延迟，触发指数退避临时隔离（带最大驱逐比例上限 `max_ejection_percent`，如 50%，防止全盘误杀）。
- **慢启动（Slow Start）**：新上线或刚恢复健康的实例在 `slow_start_window`（如 30s）内权重从极低值线性爬升至目标权重，避免 JIT 预热/缓存冷启动期间瞬间被打垮。

---

## 4. 企业级高级流量治理原语（融合 Nginx + BFE）

### 4.1 安全重试机制与重试预算（Retry & Retry Budget）
直接复刻并增强 Nginx `proxy_next_upstream` 能力，同时严防分布式场景下的“重试风暴”：
- **严格幂等性默认边界**：默认仅对 `GET / HEAD / OPTIONS / PUT / DELETE` 且**尚未向客户端发送任何响应字节**时允许重试；非幂等 `POST / PATCH` 默认不自动重试（除非显式开启或仅在“TCP 连接尚未建立前”重试）。
- **精确触发条件**：可配置 `retry_on = ["connect_error", "reset", "timeout", "http_502", "http_503", "http_504"]`，严格控制 `max_tries`（默认 2）与总重试截止时间 `retry_timeout`。
- **跨 SubCluster 容灾重试**：同 SubCluster 选不到健康节点或首试失败时，可配置是否允许跨机房（Cross-SubCluster）兜底一次。
- **重试预算（Retry Budget）**：按 Cluster 维度限制最近滑动窗口内重试请求占总请求的比例上限（如 `<= 20%`），避免后端整体过载时重试流量将系统彻底压垮。

### 4.2 流量染色（Traffic Tagging，借鉴 BFE `mod_tag`）
- 在路由或插件阶段根据 Condition DSL 为请求打上不可变标签集合（如 `tags = ["canary:v2", "vip_user", "bot_suspect"]`）。
- 染色标签可驱动三大能力：
  1. **全链路灰度路由**：下游路由与 SubCluster 选择可直接匹配 `route.tags` 并自动透传 `X-Ferry-Tag` 至上游微服务。
  2. **差异化策略**：仅对特定 Tag 开启限流、日志全量采样或切换缓存策略。
  3. **多维观测拆解**：在实时看板与 Prometheus/ClickHouse 中按 Tag 实时对比灰度版本与基线版本的错误率与 P99 延迟。

### 4.3 异步流量镜像（Traffic Mirroring / Shadowing，借鉴 Nginx `mirror`）
- 将命中条件的真实线上流量按比例（如 1%~100%）异步复制一份发送至影子 Escaper（压测集群、新版本灰度环境或安全审计旁路）。
- **隔离铁律**：
  - 镜像请求完全异步执行（Fire-and-Forget），其响应直接丢弃，**绝不阻塞主链路，也绝不影响主请求状态码**。
  - 配置独立内存缓冲上限与并发数上限；当影子后端慢或宕机时直接静默丢弃镜像请求并递增 `mirror_dropped_total` 指标，保证零反压。

### 4.4 自定义降级与错误拦截（Fallback / `on_error`，借鉴 Nginx `error_page`）
- 当上游返回特定错误（`502/503/504`）或触发 `BLACKHOLE` / 熔断时，支持拦截响应并执行降级动作：
  - 返回预设静态兜底页 / JSON（带 `Retry-After`）。
  - 内部重定向至备用 Escaper（如从动态 API 降级至只读静态快照或 S3 兜底桶）。
  - 配合缓存引擎触发 `Stale-If-Error` 返回过期缓存。
