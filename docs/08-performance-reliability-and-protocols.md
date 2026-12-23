# 08. 性能工程、背压流控与核心协议规范

本文档聚焦生产环境中最容易决定网关生死的“硬核工程细节”：借鉴 **Nginx** 的内存与背压控制、连接池治理与限速哲学，借鉴 **BFE** 的集群 TLS 会话复用与高可用实践，同时定义 Ferry 核心组件间通信协议草案与性能/质量验收基线。

---

## 1. 背压、缓冲模式与现代流式场景适配（借鉴 Nginx）

反向代理面临两类截然相反的流量模式，若采用一刀切的缓冲策略，要么拖死上游，要么卡死流式业务。Ferry 按 Route / Location 提供显式的 **缓冲与背压模式切换**：

| 模式 | 典型场景 | 策略与内存保护机制 |
| :--- | :--- | :--- |
| **`buffered`（默认 Web/API）** | 常规网站、移动端弱网客户端、CDN 静态与 API 响应 | 开启上游响应有界缓冲（内存 RingBuffer，如默认 64KB~256KB，超限可选落临时盘或触发背压）。快上游写完即刻归还连接池，隔离慢客户端，防止上游线程池耗尽。 |
| **`streaming`（零延迟流式）** | **AI LLM SSE（`text/event-stream`）**、gRPC Streaming、WebSocket、Chunked 实时日志 | 禁用响应聚合缓冲，每个上游数据块到达后立即 `flush` 至客户端；同时保持 TCP 级背压（客户端接收窗口满时暂停读取上游，防止网关 OOM）。 |
| **`request_streaming`** | 大文件上传、对象存储直传、视频推流 | 默认支持流式转发请求体（无需整包落盘），仅当开启深度 WAF Body 检查时按 `waf_max_inspect_bytes`（如 1MB）进行前置有界窗口缓存检查。 |

### 全链路超时矩阵（Timeout Matrix）
任何网络 I/O 均禁止无限等待，统一在 Listener / Route / Escaper 三级可继承覆盖：

| 超时项 | 默认建议值 | 防护目标 |
| :--- | :---: | :--- |
| `tls_handshake_timeout` | `10s` | 防 TLS 慢速握手连接耗尽 |
| `protocol_peek_timeout` | `3s` | 单端口 ProtocolMux 首包嗅探超时，防空连接占坑 |
| `client_header_timeout` | `15s` | 防 Slowloris 慢速请求头攻击 |
| `client_body_timeout` | `30s` (读间隔) | 防慢速 POST Body 攻击 |
| `client_keepalive_timeout` | `65s` | 空闲客户端长连接自动回收 |
| `upstream_connect_timeout` | `3s` | 快速感知后端不可达并触发重试/切换 |
| `upstream_first_byte_timeout` | `30s` | 上游首字节（TTFB）超时；AI/慢查询路由可按需调大 |
| `upstream_read_timeout` | `60s` (读间隔) | 流式响应相邻数据帧最大静默间隔 |
| `upstream_write_timeout` | `30s` | 向上游写入请求体超时 |

---

## 2. 多维精细限流与带宽整形（借鉴 Nginx）

超越单一的“QPS 限流”，Ferry 在传输层与插件层提供四维资源保护：

1. **并发连接限制（`limit_conn`）**：
   - 支持按 `client_ip`、`tenant`、`route` 限制同时活跃连接数；超出返回 `429` 或直接丢弃，防慢连接与 WebSocket 耗尽 FD。
2. **精细请求频控（`limit_req`）**：
   - 支持令牌桶（允许可控突发 `burst` + `nodelay`）与滑动窗口计数两种算法；限流 Key 支持任意上下文变量组合（如 `req.client_ip + ":" + req.path` 或 `auth.user`）。
   - 集群模式下支持本地内存超高速限流（默认）与基于 Redis/控制面的分布式近似配额同步（可选）。
3. **连接级带宽整形（`limit_rate` / `limit_rate_after`，CDN 刚需）**：
   - 借鉴 Nginx 的经典设计：支持按路由/响应类型配置单连接下行速率上限，例如 `limit_rate_after = "10MB"`、`limit_rate = "2MB/s"`（视频/大文件前 10MB 满速秒开，后续平稳限速，大幅节省 CDN 峰值带宽成本）。
4. **零拷贝与大文件磁盘优化**：
   - 本地静态文件与 L2 磁盘缓存命中直出时，在明文或 kTLS 可用路径下利用 `sendfile` / 异步线程池 I/O，对超大文件支持按阈值绕过 OS Page Cache（类似 `directio`），防止大文件下载挤爆热数据内存缓存。

---

## 3. 上游连接池、动态 DNS 与优雅排空

### 3.1 上游连接池治理
- 借鉴 Nginx `keepalive` 与 Pingora 连接池，按 `(subcluster, instance, tls_profile, alpn)` 维护细粒度连接池：
  - 限制单实例最大空闲连接数（`max_idle_conns`）、单连接最大复用请求数（`max_requests_per_conn`）与最大存活时长（`max_conn_lifetime`），避免上游滚动重启时流量粘滞在旧连接上。
  - **动态 DNS 解析器（解决 Nginx 开源版经典痛点）**：当上游 Target 为域名（如 K8s Headless Service、云 ALB、对象存储域名）时，内置异步 DNS 解析器遵循记录 TTL（可设 `min_ttl` / `max_ttl` 兜底）后台无锁刷新 IP 列表，并自动平滑摘除失效 IP。

### 3.2 全协议优雅排空（Graceful Drain）
在配置冷重启（Socket Handover）或节点缩容下线时，按协议执行零中断排空：
- **HTTP/1.1**：停止接受新连接后，对存量活跃连接在下次响应头中注入 `Connection: close`，待当前请求完毕立即关闭。
- **HTTP/2 & HTTP/3**：发送两阶段 `GOAWAY` 帧（第一阶段 `last_stream_id = MAX` 提示客户端切新连接，间隔 1 RTT 后发送精确 `last_stream_id` 拒绝新流），等待在途流完成直至 `graceful_shutdown` 超时。
- **L4 TCP / WebSocket**：新连接由新进程承接，旧进程保留存量长连接直至自然断开或达到配置排空上限。

---

## 4. 生产级 TLS 细节（融合 Nginx + BFE + VEY）

除基础 ACME 与 Keyless TLS 外，补齐四大易被忽略的生产细节：
1. **防扫源握手拒绝（`ssl_reject_handshake`，借鉴 Nginx）**：
   - 针对未匹配任何已配置 SNI（或通过裸 IP 扫描 443 端口）的 TLS 握手，默认可配置直接发送 `unrecognized_name` Alert 终止握手，不返回任何默认证书，防止源站域名与证书资产暴露。
2. **集群 TLS Session Ticket Key 自动轮转（借鉴 BFE）**：
   - 单机模式下按周期（如每 1 小时）自动轮转加密密钥并保留最近 3 代密钥用于解密，兼顾前向安全性与 1-RTT/0-RTT 会话复用率。
   - 集群模式下由 `ferry-control` 统一生成并经安全信道分发轮转密钥，确保客户端跨边缘节点重连时仍能命中 TLS Session Resumption，显著降低握手 CPU 与 RTT。
3. **客户端双向认证（mTLS）**：支持按 Listener 或 Tenant 配置独立 CA Bundle、CRL/OCSP 校验与证书主题字段提取（注入 `tls.client_cert_cn` 供 Condition DSL 与授权插件使用）。
4. **TLS 1.3 0-RTT 防重放边界**：仅允许对显式标记为安全的幂等路由开启 `early_data`，并在转发上游时自动附加 `Early-Data: 1` 头（遵循 RFC 8470）。

---

## 5. 核心组件通信协议规范草案

在进入代码阶段前，先固化三个最核心的跨进程/跨节点边界协议，确保后续 Rust/Go 扩展完全解耦。

### 5.1 控制面同步协议（`proto/control.proto`）
采用基于 Revision 的增量状态同步（融合 GoEdge NodeTask 与 Envoy Delta xDS 优点）：

```protobuf
syntax = "proto3";
package ferry.control.v1;

service ControlPlane {
  // 1. 配置快照与增量同步双向流
  rpc SyncConfig(stream ConfigAck) returns (stream ConfigDelta);
  // 2. 实时高优指令通道（清缓存、封IP、触发诊断）
  rpc CommandChannel(stream CommandResult) returns (stream NodeCommand);
  // 3. 节点心跳与聚合遥测上报
  rpc ReportTelemetry(stream NodeTelemetry) returns (TelemetryAck);
}

message ConfigDelta {
  uint64 revision = 1;
  bool is_full_snapshot = 2;
  repeated ResourceUpdate updates = 3; // tenant / route / escaper / plugin / cert / ticket_keys
  repeated string removed_keys = 4;
  bytes sha256_checksum = 5;
}

message ConfigAck {
  string node_id = 1;
  uint64 applied_revision = 2;
  bool ok = 3;
  string error_message = 4;            // 校验失败时节点保留旧快照并回传精确错误原因
}
```

### 5.2 权限隔离防火墙协议（`ferry-fw` Unix Socket）
通信走本地 Unix Domain Socket（`/run/ferry/fw.sock`，权限 `0660`），采用极简 JSON-RPC 或长度前缀 Protobuf，确保 `ferry-fw` 代码量极小、易于安全审计：

```jsonc
// 批量封禁恶意 IP（直接写入 nftables Named Set，内核自动 TTL 过期）
{"op": "ban_ips", "entries": [{"cidr": "203.0.113.42/32", "ttl_sec": 600, "action": "drop"}]}

// 响应
{"ok": true, "applied": 1, "active_set_size": 1284}
```

### 5.3 Keyless 私钥卸载协议（`ferry-keyless`）
> 本节为早期草案。实际落地协议为 4 字节大端长度前缀 + JSON 帧，请求字段为 `key_id`、`scheme`、`message_b64`（传输完整待签名消息而非摘要），不兼容 Cloudflare Keyless 协议，详见 [RFC 22](22-keyless-ssl-and-ingress-key-isolation-design.md)。

兼容 Cloudflare Keyless SSL 语义（借鉴 `vey-keyless`），通过 mTLS 长连接多路复用传输：
- 请求载荷：`cert_ski`（证书 SubjectKeyIdentifier）、`signature_algorithm`（RSA-PSS / ECDSA-P256 等）、`digest`（待签名握手摘要）。
- 响应载荷：`signature` 原始签名与错误码；边缘节点全程不接触私钥字节。

---

## 6. 性能 SLA、基准测试与质量保障体系

为了避免“纸上性能”，Ferry 从 Phase 1 起就将性能基线、正确性测试与零中断验证纳入 CI 门禁：

### 6.1 性能对标基线（Benchmark Targets）
在相同硬件与压测工具（`wrk2` / `oha` / `vey-bench`）下，以 **Nginx（同核 Worker）** 与 **Pingap** 为直接参照系：

| 指标维度 | 目标基线（Phase 1–3 验收红线） |
| :--- | :--- |
| **纯 L7 反代吞吐（Keep-Alive）** | 达到同核 Nginx 的 **90% ~ 115%**，优于 Go 同类代理 30%+ |
| **P99 / P99.9 额外代理延迟** | 局域网空载转发增加延迟 **P99 < 1.5ms，P99.9 < 5ms**（无 GC STW 毛刺） |
| **单二进制冷启动与内存占用** | 空载 RSS **< 30MB**（单机含内嵌 UI），万级空闲 TLS 长连接内存可控且无泄漏 |
| **L1 内存缓存命中 QPS** | 单 8 核节点静态热点对象命中 **> 200k RPS** |
| **热重载（ArcSwap）丢包率** | 满载压测下连续 100 次路由/证书热更新，**0 错误、0 连接中断、P99 抖动 < 5ms** |
| **冷重启（Socket Handover）丢包率** | 满载压测下执行二进制平滑升级，**0 失败请求、0 SYN 丢失** |

### 6.2 自动化质量保障矩阵
1. **协议一致性测试**：覆盖 HTTP/1.1 请求走私（Request Smuggling：CL/TE 冲突严格拒绝）、HTTP/2 帧合规、WebSocket Upgrade、Range 分片边界、SSE 实时 flush。
2. **模糊测试（Fuzzing）**：对 `ProtocolMux` 首包解析、Condition DSL 解析器、WAF 规则匹配与 HTTP 头解析持续运行 `cargo-fuzz`，确保畸形公网报文零 Panic。
3. **混沌与容灾演练**：注入上游慢响应、随机 TCP RST、DNS 超时、`ferry-control` 断连重启（验证 LKG 本地兜底）、`ferry-fw` 进程重启（验证数据面不阻塞降级）。
4. **配置迁移验证**：针对 Nginx / BFE / GoEdge 导入器建立 Golden Test 样例集，确保导入配置可 100% 通过 `ferry-ctl test` 并提供清晰的不支持指令迁移报告。
