# 任务生命周期阶段与状态码总导航

Ferry 的入站反向代理域（**Ingress**，对标 `g3tiles`）与出站正向代理域（**Egress**，对标 `g3proxy`）拥有完全独立的状态码命名空间（`ING_*` 与 `EGR_*`）和阶段管线。请按你正在排查的流量方向进入对应专册：

| 流量方向 | 典型场景 | 专属参考手册 | 配套排障手册 |
| --- | --- | --- | --- |
| **Ingress 入站域** (`ING_*`) | 外部用户/客户端访问 Ferry 背后的业务服务（HTTP/HTTPS、双向 mTLS、WAF、多级缓存、两级 GSLB、WebSocket、多模型 Failover） | **[Ingress 入站域任务阶段与状态码参考手册](ingress-stages-and-reason-codes.md)** | [Ingress 链路排障手册](../runbook-ingress-troubleshooting.md) |
| **Egress 出站域** (`EGR_*`) | 内部服务、AI Agent 或本机工作站把 Ferry 当作正向代理访问外部互联网（`HTTP CONNECT`、407 鉴权、域名白名单、反 SSRF、`ProxyChain`、Selective MITM + Prompt DLP） | **[Egress 出站域任务阶段与状态码参考手册](egress-stages-and-reason-codes.md)** | [Egress 链路排障手册](../runbook-egress-troubleshooting.md) |

---

## 双域共用的三项观测机制

1. **公网防拓扑泄露（`Safe`）与认证透视（`Verbose`）双模 `Proxy-Status`**：
   - 默认无 `X-Ferry-Trace`（Level `0`）时，正常 `2xx`/`3xx` 仅返回 `x-request-id`；发生 `>= 400` 错误时返回隐藏真实节点名与内部级联拓扑的 `Proxy-Status: ferry; error=<rfc9209_token>; details="<REASON_CODE> (<request_id>)"`（源码见 `crates/ferry-trace/src/headers.rs`）。
   - 来自 `[trace] trusted_cidrs` 或携带 `ferry-ctl trace-token` 签名令牌发送 `X-Ferry-Trace: 1..4` 时，展开真实 `node_id`、`next-hop`、多跳级联链及 W3C `Server-Timing` 阶段耗时（详见 [`Server-Timing` 耗时拆账指南](../runbook-trace-and-timing-analysis.md)）。
2. **Prometheus 统一原因码指标**：
   - 双域所有请求的最终 `reason_code` 实时汇总至 `ferry_trace_reason_total{direction="ingress|egress", code="..."}` 及 `GET /api/traces/summary`。
3. **跨两域的端到端智能体调用关联**：
   - 当一次 AI Agent 调用先进入 Ingress 网关、再经由 Egress 网关访问外部工具或模型时，两段链路自动通过 W3C `traceparent` 共享同一个 32 位 `trace_id`，可通过 `ferry-ctl trace <trace_id>` 一键拉出完整跨跳瀑布树。
