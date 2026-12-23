# 09. 合规与审计架构设计（内置留痕 + ICAP / gRPC ExtProc 双协议外审）

在金融、政企、跨境电商与 AI 应用场景下，网关面临越来越严格的合规要求（如 **等保 2.0、金融行业数据安全规范、SOC2、PCI-DSS、GDPR、生成式 AI 内容安全合规**）。

Ferry 拒绝在“全部塞进数据面 Module”与“全部强走外部 ICAP”之间做非此即彼的妥协，而是先按业务本质将合规审计解耦为 **留痕型审计** 与 **在线内容审查** 两类，构建 **“数据面轻内核留痕与预过滤 + 独立外置双协议审查（ICAP + gRPC ExtProc）+ 控制面三权分立”** 的三层混合合规体系。

---

## 1. 核心架构：两类审计解耦与三层混合模型

| 审计类型 | 核心合规目标 | 主链路模式 | 引擎形态特征 | Ferry 架构落点 |
| :--- | :--- | :---: | :--- | :--- |
| **留痕与行为审计**<br>（Forensic / SIEM） | 等保日志留存 ≥180 天、访问与操作防篡改归档、敏感字段（PII）脱敏、SOC/SIEM 联动 | **异步旁路**（绝不阻塞） | 极轻、高频、强可靠性 | **数据面内置 `audit_log` Module** + 控制面操作审计 |
| **在线内容合规审查**<br>（Inline DLP / AV / AI 护栏） | 上传/下载防泄密（DLP、PDF/Office/ZIP 解析）、病毒扫描（ClamAV/商业 AV）、敏感词与 AI LLM Prompt/Response 实时审核及打码 | **同步阻断/改写**（或异步追封） | **极重**（大内存、CPU/GPU 密集、商业闭源或 Python AI 引擎、易 OOM） | **独立外置审计服务**，经统一 `ExternalAudit` 插件通过 **ICAP** 或 **gRPC ExtProc** 调用 |

### 端到端合规审计流转拓扑

```mermaid
flowchart TB
    Req["Client Request / Response"]

    subgraph DataPlane["ferry-node (Data Plane)"]
        LogMod["Layer 1: Built-in audit_log Module\n(PII Masking + Hash Chain + Async Sink)"]
        PreFilter["Layer 2: Condition DSL Pre-Filter\n(Tenant / MIME / Method / Path / Size)"]
        AuditRouter["Layer 3: ExternalAudit Plugin\n(sync_inline | async_mirror / fail_open | fail_closed)"]
        Bypass["Fast Bypass (Static / Non-Sensitive Traffic)"]
    end

    subgraph ExternalAudit["Isolated Compliance & Audit Services (Independent Scaling)"]
        ICAP["ICAP Servers (RFC 3507)\nClamAV / Commercial DLP / Legacy Appliances"]
        ExtProc["gRPC ExtProc Services\nCustom DLP / Python AI & LLM Guardrails"]
    end

    subgraph Archive["Tamper-Evident Storage & SIEM"]
        WORM["WORM Object Storage (S3 Lock / OSS)"]
        SIEM["ClickHouse / Kafka / Syslog SIEM"]
    end

    Req --> PreFilter
    PreFilter -- "Unmatched (90%+ Static/Normal)" --> Bypass
    PreFilter -- "Matched Sensitive Traffic" --> AuditRouter
    AuditRouter -- "REQMOD / RESPMOD + Preview" --> ICAP
    AuditRouter -- "Bi-Di Streaming Chunks" --> ExtProc
    Bypass --> LogMod
    AuditRouter --> LogMod
    LogMod -. "Signed Batch" .-> WORM
    LogMod -. "Structured JSON / CEF" .-> SIEM
```

### 为什么重型内容审查必须“进程外独立部署”？
1. **故障隔离与稳定性**：压缩包解压炸弹、复杂文档解析、商业 AV 或 AI 推理极易触发内存飙升与崩溃，独立进程/集群部署可确保网关数据面零连带宕机。
2. **组织合规与权责隔离**：满足监管对“业务转发面”与“安全审计面”独立部署、独立升级、独立权限域的要求。
3. **技术栈与商业生态解耦**：安全团队可自由使用商业闭源 DLP、ClamAV，或使用 Python/Go/C++ 开发自研风控与 AI 护栏模型，无需侵入 Rust 数据面核心代码。

---

## 2. Layer 1：数据面内置留痕审计与防篡改归档（`audit_log` Module）

Standalone 与 Cluster 模式开箱即用，零外部审查依赖即可满足基础合规留痕要求：

1. **标准化合规字段集**：
   - 完整记录 `timestamp_ns`、`request_id`、`tenant`、`client_ip`（含还原链路）、`auth_user` / `auth_groups`、`tls_version` / `tls_ja4` / `client_cert_cn`、`route`、`tags`、`waf_action`、`audit_verdict`、`status`、`bytes_in/out`、`upstream_addr` 及可选的请求/响应体 **SHA-256 摘要**（用于司法举证而不存明文大文件）。
2. **实时 PII 与凭据脱敏（Redaction）**：
   - 落盘与投递前在内存中完成字段级脱敏：自动剥离或掩码 `Authorization`、`Cookie`、`Set-Cookie`、敏感 Query 参数（`token`/`password`/`secret`）以及可配置的正则掩码（身份证号、银行卡、手机号、密钥前缀），确保“审计合规本身不制造新的数据泄露”。
3. **日志防篡改哈希链（Tamper-Evident Chain）**：
   - 审计归档管道按分片（如每 1000 条或每 60 秒）计算链式摘要：`H_n = SHA256(H_{n-1} || batch_payload || timestamp)`，并用节点/控制面专用签名私钥（Ed25519）生成批次签名。
   - 支持直接投递至开启 **WORM（一次写入多次读取，如 S3 Object Lock / 阿里云 OSS 合规保留策略）** 的对象存储，满足等保 ≥180 天与金融行业不可篡改留存要求；同时并行推送 ClickHouse / Kafka / Syslog（RFC 5424 / CEF）对接企业 SOC/SIEM。

---

## 3. Layer 2：Condition DSL 智能预过滤（Pre-Filter）

全量流量送外置审计会造成内网带宽翻倍与算力浪费。Ferry 复用 `ferry-expr` 条件引擎（详见 [07. 路由、条件引擎与高级流量治理设计](07-traffic-governance-and-routing.md)），在进入外置审计前执行微秒级精准筛选：

- **只审必要流量**：例如仅对 `req.method in ["POST", "PUT"]`、特定高敏 `Tenant`、特定上传路径、特定 `Content-Type`（如 `multipart/form-data`、`application/pdf`、`application/json`）或 AI 对话接口触发外审；图片、音视频切片、CSS/JS 等静态资源直接旁路跳过。
- **动态分流多审计集群**：可将文件上传送往 **ICAP 杀毒/DLP 集群**，同时将 `/v1/chat/completions` 送往 **gRPC AI 内容护栏服务**，各司其职。

---

## 4. Layer 3：双协议外置在线审查引擎（ICAP + gRPC ExtProc）

Ferry 在 `ferry-plugin` 中抽象统一的 **`ExternalAuditClient` Trait**，向上屏蔽传输协议差异，同时原生提供两套工业标准适配器：

### 4.1 协议 A：ICAP 客户端（RFC 3507，借鉴 VEY）—— 兼容传统企业安全生态
专为对接 **ClamAV（`c-icap`）、Symantec、Forcepoint、TrendMicro 及国内主流商业 DLP / 杀毒设备** 而设计：
- **双模式支持**：
  - **`REQMOD`**：审查并可改写客户端请求头与上传文件体（如拦截含机密源码的外发文件、阻断带毒附件）。
  - **`RESPMOD`**：审查并可改写上游响应头与下载体（如阻断恶意软件下载、对导出报表实时打码或加水印）。
- **性能优化必选特性**：
  - **`OPTIONS` 能力自动探测**：周期探测后端支持的 `Preview` 长度、最大连接数与 `Allow: 204`。
  - **`Preview` 预检 + `204 No Content` 快速放行**：先发送请求头与前 N 字节（如 4KB 文件魔数/头部）；若审计服务判断无需继续检查，直接返回 `204`，网关立即放行剩余流，避免 GB 级大文件无谓穿梭内网。
  - **连接池与安全加固**：维护到 ICAP Server 集群的持久化连接池与健康检查，支持 **ICAPS（TLS over ICAP）** 防止内网明文窃听；自动透传 `X-Client-IP`、`X-Authenticated-User`、`X-Ferry-Tenant` 供 DLP 识别操作人。

### 4.2 协议 B：gRPC `ExtProc` 双向流（借鉴 Envoy）—— 面向现代微服务与 AI 护栏
弥补 ICAP 协议老旧、无多路复用、难以处理流式输出（SSE / Chunked）的短板，专为 **自研合规风控服务、Python AI/LLM 内容安全护栏（Guardrails）与云原生 DLP** 设计：

```protobuf
syntax = "proto3";
package ferry.audit.v1;

service ExternalAuditProcessor {
  // 单次请求/响应全周期复用一个双向流，原生 HTTP/2 多路复用 + mTLS
  rpc Process(stream AuditRequest) returns (stream AuditResponse);
}

message AuditRequest {
  string request_id = 1;
  string tenant_id = 2;
  map<string, string> metadata = 3; // client_ip, auth_user, route, tags
  oneof phase {
    HeaderPhase request_headers = 10;
    BodyChunk request_body = 11;
    HeaderPhase response_headers = 12;
    BodyChunk response_body = 13;   // 支持 AI SSE 逐块/逐句实时审查
  }
}

message AuditResponse {
  enum Action {
    ALLOW = 0;            // 放行当前阶段
    SKIP_REMAINDER = 1;   // 类似 ICAP 204：后续 Body 分片免审直接透传
    MUTATE = 2;           // 修改 Header 或对 Body 分片执行实时脱敏/打码替换
    BLOCK = 3;            // 立即阻断并返回自定义合规拦截响应
  }
  Action action = 1;
  repeated HeaderMutation header_mutations = 2;
  bytes mutated_body = 3;
  BlockResponse block_response = 4;
  string audit_rule_id = 5;         // 命中规则编号，写入 audit_log 留痕
}
```

### 4.3 ICAP vs gRPC ExtProc 选型指引

| 维度 | `icap_audit`（RFC 3507） | `ext_proc`（gRPC 双向流） |
| :--- | :--- | :--- |
| **最佳对接对象** | ClamAV、商业 DLP、传统政企合规/防毒设备 | 自研风控/合规服务、Python AI/LLM 护栏、云原生服务 |
| **多路复用与传输** | HTTP/1.x 文本风格，依赖长连接池 | HTTP/2 二进制原生多路复用 + mTLS |
| **SSE / 流式逐块改写** | 较弱（偏向整包缓冲或 Preview 决策） | **极强**（逐块流式审查、实时敏感词替换或中止生成） |
| **大文件免传优化** | `Preview` + `204 No Content` | 首块返回 `SKIP_REMAINDER` 指令 |
| **开发与维护成本** | 无需开发（直接对接商业现成品） | 极低（Protobuf 多语言自动生成桩代码） |

---

## 5. 执行模式、容错降级与 TLS 解密合规边界

### 5.1 同步阻断 vs 异步旁路（按路由自由切换）
- **`sync_inline`（同步在线）**：请求/响应必须等待审计服务返回判决后放行或改写，适用于金融外发防泄密、病毒拦截、AI 合规强拦截。
- **`async_mirror`（异步旁路审计）**：数据面按有界缓冲镜像副本给审计服务，主流量 **0 延迟增加**；适用于大流量灰度新合规规则、事后风险巡检，审出严重违规时回调控制面或 `ferry-fw` 执行账号冻结 / IP 追封。

### 5.2 故障容错策略（`fail_closed` vs `fail_open`）
必须按 `Tenant` / `Route` 显式声明外置审计超时、连接失败或过载时的处置策略，**绝不隐式默认**：
- **`fail_closed`（安全优先，强合规推荐）**：审计服务不可用或超时，直接返回 `503 Service Unavailable`（或自定义合规提示页），遵循“宁停勿漏”。
- **`fail_open`（可用性优先）**：审计超时自动降级放行，同时强制写入 `audit_verdict = "bypass_on_error"` 告警日志并触发高优监控通知，防止外置服务抖动演变为全站 P0 事故。
- **防炸弹与扫描上限**：强制配置 `max_inspect_bytes`（如 10MB）与 `on_oversize = "block" | "allow" | "truncate"`，避免超大文件耗尽网关与审计服务内存。

### 5.3 正向/企业出口代理的 TLS 解密审计边界（借鉴 VEY）
当 Ferry 作为企业安全出口网关执行 HTTPS 内容审计（TLS MITM）时，必须严格遵守隐私与合规红线：
- 支持按 **目标域名分类 / SNI 白名单 / 用户组** 决定是否解密：对网银、个人医疗、政府政务、证书锁定（Certificate Pinning）类域名配置 **`tls_audit_bypass`** 直接 L4 透传不解密。
- 所有解密审计会话在 `audit_log` 中显式标记 `tls_inspected = true` 与签发 CA 标识，确保企业内控透明可追溯。

---

## 6. 控制面三权分立与操作合规审计（Cluster 模式）

合规不仅是“管流量”，还必须“管管理员”。在集群控制面（`ferry-control` / `ferry-admin`）落地标准 **三权分立（RBAC）**：

| 角色 | 权限边界 | 互斥约束 |
| :--- | :--- | :--- |
| **系统管理员（SysAdmin）** | 节点接入、基础网络拓扑、集群运维 | 不可篡改/删除审计日志，不可单方面关闭强制合规策略 |
| **安全策略员（SecAdmin）** | WAF 规则、外置 DLP/ICAP 策略、IP 封禁、证书与 Keyless 管理 | 策略变更自动留痕，高危变更可开启双人复核（Approval） |
| **合规审计员（Auditor）** | 全局只读查看配置快照、操作日志、访问/拦截审计与哈希校验 | **仅读权限**，无任何配置修改权限；且前两类管理员无法删除审计记录 |

所有管理 API / CLI 操作均记录操作人、来源 IP、变更前后结构化 Diff 与审批单号，并纳入与数据面同等级的防篡改归档链。

---

## 7. 声明式配置示例（TOML）

> [!NOTE]
> 本节为设计草案，含尚未实现的字段（如 `redact_patterns`），直接使用会被配置预检拒绝。可用字段以 [公共底座配置参考](reference/config-and-dsl.md) 为准。

```toml
# 1. 内置异步留痕与防篡改脱敏审计
[plugins.audit_log_default]
category = "audit_log"
redact_headers = ["Authorization", "Cookie", "X-Api-Key"]
redact_patterns = ["cn_id_card", "bank_card", "mobile_cn"]
hash_chain = true
sinks = [
  { type = "s3_worm", bucket = "corp-audit-worm", retention_days = 180 },
  { type = "clickhouse", endpoint = "http://ch.internal:8123", table = "ferry_audit" },
]

# 2. 外置 ICAP 审计（对接商业 DLP / ClamAV）
[plugins.icap_dlp_upload]
category = "icap_audit"
condition = 'req.method in ["POST", "PUT"] && req.content_length > 0'
mode = "sync_inline"          # sync_inline | async_mirror
fail_mode = "closed"          # 强合规：失联拒放
timeout = "3s"
max_inspect_bytes = "20MB"
on_oversize = "block"
reqmod_url = "icaps://dlp-cluster.internal:11344/dlp-reqmod"
preview_bytes = 4096          # 4KB 预检，放行回 204 免传剩余大文件
allow_204 = true

# 3. 外置 gRPC ExtProc 审计（对接 AI / LLM 流式护栏）
[plugins.grpc_ai_guardrail]
category = "ext_proc"
condition = 'req.path_prefix("/v1/chat/")'
mode = "sync_inline"
fail_mode = "closed"
timeout = "1500ms"
endpoint = "grpcs://ai-guardrail.internal:9443"
inspect_request_body = true
inspect_response_body = true  # 支持 SSE 流式响应逐块审查与实时打码

# 4. 在路由中按需编排（普通静态路由不挂外审，零性能损耗）
[routes.ai_chat_api]
listener = "https_443"
tenant = "ai_platform"
hosts = ["ai.example.com"]
path_prefix = "/v1/chat/"
buffering = "streaming"
plugins = ["ip_acl", "jwt_auth", "grpc_ai_guardrail", "audit_log_default"]
escaper = "llm_backend_pool"
```
