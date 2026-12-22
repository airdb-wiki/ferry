# 故障分诊：从症状找到手册

先画出失败请求的方向。用户访问 Ferry 后面的站点，查 Ingress。应用把 Ferry 当作访问外部服务的代理，查 Egress。一次智能体请求可能同时经过两条链路，需要分别记录请求编号。

| 用户看到的现象 | 所属域 | 第一项检查 | 下一步 |
| --- | --- | --- | --- |
| HTTPS 握手直接断开，未收到任何 HTTP 状态码 | **Ingress** | 用 `curl -v` 区分 `certificate required`、`unknown ca`、`bad certificate`（`clientAuth` 用途/过期）与 SNI 拒绝 | [Ingress 排障 §2.0](../runbook-ingress-troubleshooting.md#20-https--双向-mtls-握手阶段直接失败无任何-http-状态码返回) · [双向 TLS 指南](mtls.md) |
| 控制台正常，业务地址返回 404 | **Ingress** | 核对业务端口、Host、路径、尾斜杠及 `optional` mTLS 路由的 `mtls:verified` 条件 | [Ingress 排障手册](../runbook-ingress-troubleshooting.md) · [`ING_*` 状态码手册](../reference/ingress-stages-and-reason-codes.md) |
| 200 但用户看到旧内容 | **Ingress** | 比较源站版本、缓存条件和刷新时间 | [缓存验收](cache.md) · [Ingress 配置参考](../reference/ingress-config.md) |
| 浏览器或客户端请求代理认证，返回 407 | **Egress** | 判断是本级代理（`EGR_AUTH_407`）还是父代理（`EGR_CHAIN_PARENT_REJECT`）要求认证 | [Egress 排障手册](../runbook-egress-troubleshooting.md) · [`EGR_*` 状态码手册](../reference/egress-stages-and-reason-codes.md) |
| 经正向代理访问目标报 403 或 TLS 证书不受信任 | **Egress** | 用 `/api/egress/simulate` 区分白名单未命中、反 SSRF 私网阻断、Prompt DLP 拦截与 Selective MITM 根证书信任 | [出站代理实操](egress-proxy.md) · [Egress 排障手册](../runbook-egress-troubleshooting.md) |
| 429，切换模型后仍失败 | 双域 AI | 分别检查网关 `llm_quota` 配额和上游供应方配额，确认 `attempts[]` 实际重试次数 | [AI 网关设计](../14-ai-agent-gateway-dlp-and-failover.md) |
| 502、503 或 504 | 按方向分流 | 先确认是否选中上游/Escaper、是否建立连接、是否收到首字节 | [耗时拆解](../runbook-trace-and-timing-analysis.md) · [`ING_*`](../reference/ingress-stages-and-reason-codes.md) / [`EGR_*`](../reference/egress-stages-and-reason-codes.md) |
| 流式响应首字很慢或长连接中途断开 | 双域长连接 | 将首字时间（TTFB）与连接总时长分开，核对 `buffering = "streaming"` 与各层 `idle_timeout_secs` | [长连接治理](../16-long-connection-and-ferry-conn-design.md) |
| 接口访问卡顿、RTT 偏高或跨地域/跨网路由抖动 | 双域网络 | 先用 `X-Ferry-Trace: 4` 切分 Ingress 入口段与 Egress 出站段，再结合双向 `mtr -zn`、ASN 与 `ss -ti` 定位绕路或丢包 | [网络延迟与路由排查](../runbook-network-latency-troubleshooting.md) · [耗时拆解](../runbook-trace-and-timing-analysis.md) |

## 示例：谁消耗了这 950 毫秒

同一请求在客户端耗时 950 毫秒，网关观测到总耗时 870 毫秒，其中等待上游首字节 720 毫秒。先调查这段等待和源站处理。不能把 720 与 870 相加，前者已经在后者内。客户端与网关之间的 80 毫秒差异也不能直接归给网络，需要核对两端的计时口径。

## 交接给下一位值班人员

记录带时区的时间窗、链路方向、匿名请求标识、现场版本、预期与实际结果、已排除的原因和最后一次变更。附上脱敏的单条样例及对照请求。不要在公共工单粘贴 Cookie、令牌、完整提示或私钥。
