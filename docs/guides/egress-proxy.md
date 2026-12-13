# 出站代理入门：跑通正向代理、反 SSRF 与 Prompt DLP

当 Ferry 作为出站网关（Egress）部署时，**不需要配置任何 `[ingress.*]` 监听器或路由**。应用、容器或开发机通过 `HTTP_PROXY` / `HTTPS_PROXY` 将外发请求交给 Ferry，由出站策略统一管控目标域名、端口、反 SSRF 私网隔离以及敏感数据防泄漏（DLP）。

本实验在本地启动一个**纯 Egress 模式**的 Ferry 实例，依次验证域名白名单、云元数据反 SSRF 拦截、Prompt 密钥自动脱敏以及免流量的 Selective MITM 策略干跑仿真。

---

## 准备实验配置与模拟目标

沿用[本地入门](quickstart.md)中的实验目录与 `FERRY` 变量（也可单独在任意空目录执行）。先在本地 `18090` 端口启动一个回显服务，用于模拟外部模型接口并观察实际到达它的请求正文：

```bash
python3 -c '
from http.server import BaseHTTPRequestHandler, HTTPServer
class H(BaseHTTPRequestHandler):
    def do_POST(self):
        n = int(self.headers.get("Content-Length", "0"))
        body = self.rfile.read(n)
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)
HTTPServer(("127.0.0.1", 18090), H).serve_forever()
' &
mock_ai_pid=$!
```

新建纯出站配置文件 `egress-lab.toml`（确认本机 `13128` 与 `19093` 端口空闲）：

```toml
[basic]
name = "ferry-egress-lab"
mode = "standalone"
admin_addr = "127.0.0.1:19093"

[tls]
auto_mode = "local_ca"

[plugins.ai_prompt_dlp]
category = "dlp"
mode = "mask"
detectors = ["api_key", "cloud_credential", "private_key"]

[egress.mitm]
enabled = true
mitm_domains = ["api.openai.com", "api.anthropic.com"]
protect_apple_services = true

[egress.listeners.outbound_13128]
addr = "127.0.0.1:13128"
protocol = "http_connect"
require_auth = false

[egress.escapers.direct_out]
type = "direct"
connect_timeout_secs = 5

# 策略 1（高优先级）：仅允许本地模拟端口 18090 关闭反 SSRF 以验证 DLP 脱敏
[egress.policies.local_ai_sandbox]
listener = "outbound_13128"
priority = 200
allow_domains = ["127.0.0.1"]
allow_ports = [18090]
block_private_ips = false
plugins = ["ai_prompt_dlp"]
escaper = "direct_out"

# 策略 2（常规出网白名单）：开启反 SSRF，仅放行指定外部域名
[egress.policies.allowed_external]
listener = "outbound_13128"
priority = 100
allow_domains = ["api.openai.com", "*.icloud.com", "example.com"]
allow_ports = [80, 443]
block_private_ips = true
plugins = ["ai_prompt_dlp"]
escaper = "direct_out"
```

先执行静态预检，再启动进程：

```bash
"$FERRY" -c egress-lab.toml --test
"$FERRY" -c egress-lab.toml > egress-lab.log 2>&1 &
egress_pid=$!
```

---

## 第一步：零外网流量干跑仿真（`/api/egress/simulate`）

在发出真实请求前，先用管理面仿真接口验证策略命中、反 SSRF 与 Selective MITM 三道护栏的判定结果：

```bash
# 1) 命中 mitm_domains 的 AI 域名 -> 预期 allowed=true, mitm_action="decrypt_dlp"
curl --noproxy '*' -s -X POST http://127.0.0.1:19093/api/egress/simulate \
  -H 'Content-Type: application/json' \
  -d '{"dst_host":"api.openai.com","dst_port":443}'

# 2) Apple 证书固定服务 -> 预期 allowed=true, mitm_action="bypass_pinned"（强制零解密直通）
curl --noproxy '*' -s -X POST http://127.0.0.1:19093/api/egress/simulate \
  -H 'Content-Type: application/json' \
  -d '{"dst_host":"p12-contacts.icloud.com","dst_port":443}'

# 3) 云元数据地址 -> 预期 allowed=false, ssrf_blocked=true
curl --noproxy '*' -s -X POST http://127.0.0.1:19093/api/egress/simulate \
  -H 'Content-Type: application/json' \
  -d '{"dst_host":"169.254.169.254","dst_port":80}'
```

---

## 第二步：用真实代理请求验证三类边界

```bash
# 请求 1：访问未在 allow_domains 白名单中的外部域名 -> 预期 403 (EGR_POLICY_NO_MATCH)
curl -i -x http://127.0.0.1:13128 http://untrusted.invalid/

# 请求 2：尝试通过代理探测云元数据私网 IP -> 预期 403 (EGR_SSRF_PRIVATE_IP)
curl -i -x http://127.0.0.1:13128 http://169.254.169.254/latest/meta-data/

# 请求 3：经代理发送包含高敏 API Key 的请求，并开启 Level 2 诊断头
curl -i -x http://127.0.0.1:13128 http://127.0.0.1:18090/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-Ferry-Trace: 2" \
  -d '{"prompt":"check key sk-abcdefghijklmnopqrstuvwxyz123456"}'
```

| 请求 | 预期结果 | 证明了什么 |
| --- | --- | --- |
| 访问未授权域名 | `403 Forbidden`，`Proxy-Status` 含 `EGR_POLICY_NO_MATCH` | 默认拒绝白名单以外的出站目标 |
| 访问 `169.254.169.254` | `403 Forbidden`，`Proxy-Status` 含 `EGR_SSRF_PRIVATE_IP` | 在发起 TCP 建连前于本地拦截私网与云元数据地址 |
| 发送含 `sk-...` 的请求 | `200 OK`，模拟源站收到的正文中密钥已被替换为 `[REDACTED:...]` | Prompt DLP 在出境前完成原位自动脱敏 |

若在生产或本机对 `https://api.openai.com` 启用 Selective MITM 解密脱敏，只需额外配置 `[tls] storage_dir` 持久化根证书，并通过 `ferry-ctl cert export-ca -o ferry-local-ca.crt` 导出根证书加入本机或运行时信任库（详见 [Egress 配置参考](../reference/egress-config.md) 与 [Egress 排障手册 §2.6](../runbook-egress-troubleshooting.md#26-selective-mitm-按域名-https-解密与-ai-prompt-dlp-排障)）。

实验结束后停止两个后台进程：

```bash
kill -TERM "$egress_pid" "$mock_ai_pid"
```

**下一步**：[Agent 出口边界评审](agent-egress.md) · [Egress 状态码与阶段手册](../reference/egress-stages-and-reason-codes.md) · [Egress 排障手册](../runbook-egress-troubleshooting.md)。
