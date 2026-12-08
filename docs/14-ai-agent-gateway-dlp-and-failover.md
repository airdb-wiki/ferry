# 14. AI Agent 网关架构设计：Prompt DLP 出境防泄漏、Token 配额（TPM/RPM）与多模型自动 Failover

> **核心定位**：让 Ferry（**AGW · Agent Gateway · "Agent Going Well"**）从通用边缘网关升级为原生面向企业大模型与 AI Agent 场景的安全与流量治理底座——在不引入外部重型依赖的前提下，提供**微秒级出境数据防泄漏（DLP）**、**精确到 Token 维度的双桶配额回冲限流（TPM/RPM）**以及**主模型故障/限流时的零中断跨厂商模型切换（Priority Failover）**。

---

## 1. 整体请求与响应生命周期

```mermaid
flowchart LR
    A["AI Agent / App<br/>POST /v1/chat/completions"] --> B["DlpPlugin / audit.dlp<br/>密钥·PII 校验·原位脱敏或阻断"]
    B -->|"WORM SHA-256 哈希链"| AUD["ferry-audit"]
    B --> C["LlmQuotaPlugin<br/>RPM + 预估 Prompt TPM 扣减"]
    C --> D["UpstreamPool (priority_failover)<br/>Tier 1: OpenAI gpt-4o"]
    D -.->|"429 / 503 / Timeout<br/>自动重写 JSON model & API Key"| E["Tier 2: Backup Qwen / Claude"]
    D --> F["on_response_body_chunk<br/>解析 usage.total_tokens 差额回冲"]
    E --> F
    F --> G["CompressPlugin<br/>zstd / br / gzip 协商编码"]
```

---

## 2. Prompt / 敏感数据出境 DLP 防泄漏（联动 `ferry-audit`）

### 2.1 为什么普通正则 DLP 在生产环境容易翻车？
传统仅靠粗放正则（如 `\d{16,19}`）做敏感信息拦截会出现大量误杀：业务日志中的 16 位雪花订单号、毫秒时间戳会被误判为银行卡号导致正常 Prompt 被 `403` 阻断。Ferry 在 `ferry-audit::dlp` 中引入了**“预编译特征匹配 + 数学校验位二次核验”**两级判定机制：

| 检测器分类 (`detectors`) | 规则标识 (`rule`) | 识别特征与防误杀核验机制 |
| :--- | :--- | :--- |
| `api_key` | `OPENAI_KEY` / `ANTHROPIC_KEY` / `GITHUB_TOKEN` / `SLACK_TOKEN` / `GOOGLE_API_KEY` | 匹配 `sk-` / `sk-proj-` / `sk-ant-` / `ghp_` / `github_pat_` / `xoxb-` / `AIza` 高熵前缀密钥 |
| `cloud_credential` | `AWS_ACCESS_KEY` | 匹配 `AKIA` / `ASIA` + 16 位大写字母数字 |
| `private_key` | `PEM_PRIVATE_KEY` | 匹配 `-----BEGIN (RSA\|EC\|OPENSSH\|ENCRYPTED)? PRIVATE KEY-----` |
| `credit_card` | `CREDIT_CARD` | 13~19 位数字序列 + **Luhn 模 10 校验算法** + 全同数字排除（普通订单号 0 误杀） |
| `cn_id` | `CN_RESIDENT_ID` | 18 位行政区划/出生日期结构 + **ISO 7064 Mod 11-2 权重校验位算法** |
| `ssn_us` / `phone_cn` / `email` | `US_SSN` / `CN_MOBILE` / `EMAIL_ADDRESS` | 按需启用的高频个人隐私标识（含 SSN 非法号段 `000/666/9xx` 过滤） |
| `prompt_injection` | `PROMPT_EXFILTRATION` | 识别典型越狱与套取系统提示词话术（`ignore previous instructions`、`reveal your system prompt` 等） |
| `custom_patterns` | `<企业自定义名称>` | 支持企业注入内部项目代号、私有 Token 前缀正则 |

### 2.2 三种处置模式与红蓝战时态势联动

1. **`mode = "block"`（强阻断）**：
   - 发现敏感数据立即短路拦截，返回 `403 Forbidden`，并在 RFC 9209 `Proxy-Status` 中输出标准化原因码 `ING_DLP_BLOCK`（入站）或 `EGR_DLP_BLOCK`（出站）。
2. **`mode = "mask"`（单遍原位脱敏放行 —— AI Agent 推荐默认）**：
   - 自动合并重叠命中区间，在单次内存扫描中将敏感片段精准替换为 `[REDACTED:OPENAI_KEY]`、`[REDACTED:CREDIT_CARD]` 等可读占位符，自动修正 `Content-Length` 后将**安全净化后的 Prompt** 发往上游大模型，既不打断 Agent 工作流，又确保核心凭据零出境。
3. **`mode = "audit_only"`（静默留痕 + 战时自动提级）**：
   - 常态（`Normal` / `Alert`）下仅打标 `dlp:alert:<rules>` 并写入审计链；一旦控制面切换至 **`Wartime`（战时）** 或 **`Lockdown`（封锁）** 态势，无需修改配置文件，0ms 自动提级为 `block` 强阻断。

### 2.3 双部署挂载点与 `ferry-audit` WORM 哈希链联动
- **全局兜底（`[audit.dlp]`）**：在 `ferry.toml` 开启 `[audit.dlp] enabled = true` 后，所有进入 Ingress `Upstream::Pool` 的请求体以及通过 Egress 明文 HTTP 出网的载荷均自动受检。
- **精细化插件（`[plugins.<name>] category = "dlp"`）**：可按不同租户或路由配置差异化策略（如内部私有化模型用 `audit_only`，公网 SaaS 模型用 `mask` 或 `block`），同时扫描 URL Query（防止 `?key=sk-...` 泄漏）与 Body。
- **统一防篡改取证**：无论由全局钩子还是路由插件触发，每次命中均写入 `ferry-audit` 的 SHA-256 防篡改哈希链（`DLP_BLOCK` / `DLP_MASK` / `DLP_ALERT`），并在 `/api/audit/stats` 与 Prometheus `/metrics`（`ferry_audit_dlp_actions_total`）实时聚合。

---

## 3. Token 级双维度配额限流（TPM / RPM）与真实消耗回冲

普通网关按 QPS/RPS 限流无法防御大模型场景下的“低频长上下文巨型 Prompt 打爆账单或 GPU 显存”。Ferry 在 `ferry-ratelimit::token_quota` 与 `LlmQuotaPlugin` 中实现了 **RPM（Requests Per Minute）+ TPM（Tokens Per Minute）双桶联动 + 响应后置回冲对账**：

1. **多维隔离键（`key`）**：支持 `tenant`、`user`、`api_key`（对 `Authorization` / `X-Api-Key` 取 SHA-256 指纹，绝不在内存明文驻留密钥）、`model`（自动从请求 JSON `"model"` 字段或 `X-Llm-Model` 提取）及任意 `+` 组合键（如 `tenant+model`）。
2. **前置微秒级预估扣减（`on_request_body_chunk`）**：
   - 自动解析 OpenAI `messages`（含多模态文本数组 + 每条消息 ChatML framing 开销）或 Anthropic `system`/`messages`/`prompt`；
   - 采用零外部词表依赖的中英文感知 BPE 启发式估算（ASCII 约 4 字节/Token，CJK 汉字约 1.8 字/Token；亦支持上游调用方通过 `X-Token-Cost` 显式传入精确开销）；
   - 同时原子校验 RPM 桶与 TPM 桶，超限时立即返回兼容 OpenAI SDK 的 `429 Too Many Requests` JSON（含 `Retry-After` 与 `ING_LLM_TPM_LIMITED` / `ING_LLM_RPM_LIMITED` 原因码）。
3. **后置真实 `usage` 差额回冲对账（`on_response_body_chunk`）**：
   - 大模型生成流/响应携带的 Completion Tokens 在请求发起前无法精准预知；
   - 当上游返回 JSON 包含 `"usage": {"total_tokens": T}`（OpenAI 规范）或 `"usage": {"input_tokens": I, "output_tokens": O}`（Anthropic 规范）时，Ferry 自动计算 `预扣值 - 真实总消耗` 差额并回冲至该租户的 TPM 桶，同时在响应头输出：
     - `X-RateLimit-Limit-Requests` / `X-RateLimit-Remaining-Requests`
     - `X-RateLimit-Limit-Tokens` / `X-RateLimit-Remaining-Tokens`
     - `X-Ferry-Estimated-Tokens` / `X-Ferry-Actual-Tokens`

---

## 4. 多模型优先级自动 Failover 与协议头/模型名改写

当主力云端模型（如 OpenAI `gpt-4o`）遭遇 `429 Rate Limit`、`502/503/504` 或跨洋抖动超时时，传统负载均衡无法直接切往另一家模型服务商（因为**目标模型的 `"model"` 字段名、`Host` 头和 `Authorization` API Key 全都不一样**）。

Ferry 在 `ferry-upstream` 中原生内置了 **`lb = "priority_failover"` + SubCluster/Target 级协议改写**：

- **确定性优先级选路（`failover_order`）**：常态下 100% 优先路由至排位第一的健康模型集群；一旦收到 `retry.on` 中配置的状态码（如 `http_429`、`http_502`、`http_503`）或建连/首包超时（配合 `allow_non_idempotent = true` 支持 `POST` 推理接口重试），同一次请求在网关内存内立即按序切换至下一顺位集群。
- **跨厂商四要素自动改写**：
  - `model_override`：原位重写 JSON 请求体中的 `"model"` 字段（如从 `"gpt-4o"` 自动改写为 `"qwen2.5-72b-instruct"`）；
  - `host_override`：重写上游 HTTP `Host` 头以适配云厂商虚拟主机校验；
  - `api_key`：支持 `env://...` / `file://...` 密钥引用，自动替换为对应厂商的 `Authorization: Bearer <key>`；
  - `path_override`：按需改写不同兼容网关的 URI 路径。
- **全链路透明可观测**：发生切换后自动在响应头注入 `X-Ferry-Model-Selected: <最终命中模型>` 与 `X-Ferry-Failover-Count: <切换次数>`，并在 `FlightRecorder` 的 `attempts[]` 中完整记录每一跳的失败原因与耗时。

---

## 5. 完整配置范例

```toml
[plugins.prompt_dlp]
category = "dlp"
mode = "mask" # block | mask | audit_only
detectors = ["api_key", "cloud_credential", "private_key", "credit_card", "cn_id", "prompt_injection"]

[plugins.ai_quota]
category = "llm_quota"
key = "tenant+model"
rpm = 120
tpm = 100000

[ingress.upstreams.llm_router]
type = "upstream_pool"
lb = "priority_failover"
failover_order = ["openai_primary", "azure_backup", "local_qwen"]
retry = { max_tries = 3, budget_ratio = 1.0, on = ["connect_error", "timeout", "http_429", "http_502", "http_503", "http_504"], allow_non_idempotent = true }

[ingress.upstreams.llm_router.subclusters.openai_primary]
model_override = "gpt-4o"
host_override = "api.openai.com"
api_key = "env://OPENAI_API_KEY"
targets = [{ addr = "10.10.1.10:8080", weight = 10 }]

[ingress.upstreams.llm_router.subclusters.azure_backup]
model_override = "gpt-4o-2024-11"
host_override = "corp-aoai.openai.azure.com"
api_key = "env://AZURE_OPENAI_KEY"
targets = [{ addr = "10.10.2.10:8080", weight = 10 }]

[ingress.upstreams.llm_router.subclusters.local_qwen]
model_override = "qwen2.5-72b-instruct"
targets = [{ addr = "10.10.3.10:8000", weight = 10 }]

[ingress.routes.ai_chat]
listener = "http_8080"
hosts = ["ai.example.com"]
path_prefix = "/v1/"
plugins = ["prompt_dlp", "ai_quota"]
upstream = "llm_router"
```
