# 双向 TLS（mTLS）：入站客户端验签、身份路由与出站加密回源

普通单向 HTTPS 只让客户端验证网关的身份。开启双向 TLS（mTLS）后，网关在 TLS 握手层同时校验客户端证书链，并将通过核验的客户端证书 `CN` 与 `SHA-256` 指纹注入回源请求；当上游源站也要求双向认证时，Ferry 还能作为 mTLS 客户端向上游发起加密回源与主动健康检查。

本指南在本地用两套独立的 CA（服务端 CA 与客户端 CA）完整演练**入站强制验签（`require`）**、**同端口公开/零信任混合路由（`optional` + Condition DSL）**、**防伪造请求头清洗**以及**网关到上游的出站 mTLS**。

---

## 准备实验证书

沿用[本地入门](quickstart.md)中的 `ferry-lab` 目录以及 `FERRY`、`FERRY_CTL` 可执行文件路径。新建 `mtls-certs` 目录：

- **服务端证书**可直接由 `ferry-ctl cert init` 零依赖生成（自动包含 `EKU = serverAuth` 与 `localhost` / `127.0.0.1` SAN）；
- **客户端证书**必须包含 `extendedKeyUsage = clientAuth`（`rustls` 的 `WebPkiClientVerifier` 会拒绝仅带 `serverAuth` 用途的证书），以下使用系统 `openssl` 签发一套独立的客户端 CA 与客户端证书 `agent-order-svc`。

```bash
FERRY_CTL="$(dirname "$FERRY")/ferry-ctl"
mkdir -p mtls-certs

# 1) 生成服务端 Root CA (ferry-local-ca.crt) 与服务端证书 (server.crt / server.key)
"$FERRY_CTL" cert init --dir mtls-certs -d backend.ferry.local

# 2) 生成独立的客户端 Root CA (client-ca.crt) 及带 clientAuth 用途的客户端证书
openssl ecparam -name prime256v1 -genkey -noout -out mtls-certs/client-ca.key
openssl req -x509 -new -key mtls-certs/client-ca.key -sha256 -days 365 \
  -subj "/CN=Ferry Lab Client CA" -out mtls-certs/client-ca.crt

openssl ecparam -name prime256v1 -genkey -noout -out mtls-certs/client.key
openssl req -new -key mtls-certs/client.key \
  -subj "/CN=agent-order-svc" -out mtls-certs/client.csr
printf "basicConstraints=CA:FALSE\nkeyUsage=digitalSignature\nextendedKeyUsage=clientAuth\n" > mtls-certs/client-ext.cnf
openssl x509 -req -in mtls-certs/client.csr \
  -CA mtls-certs/client-ca.crt -CAkey mtls-certs/client-ca.key -CAcreateserial \
  -days 365 -sha256 -extfile mtls-certs/client-ext.cnf -out mtls-certs/client.crt

# 3) 用内置证书检查器核对两张证书的 Subject、Issuer 与剩余有效期
"$FERRY_CTL" cert inspect mtls-certs/server.crt
"$FERRY_CTL" cert inspect mtls-certs/client.crt
```

---

## 实验一：入站强制 mTLS（`client_auth = "require"`）与身份头防伪造

先启动一个模拟上游（端口 `18082`），把收到的 `x-ferry-client-cert-cn` 与 `x-ferry-client-cert-sha256` 请求头原样打印回响应体，用来验证网关是否真的清洗了外部伪造头并写入实测证书身份。

```bash
python3 -c '
from http.server import BaseHTTPRequestHandler, HTTPServer
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        cn = self.headers.get("x-ferry-client-cert-cn", "<none>")
        fp = self.headers.get("x-ferry-client-cert-sha256", "<none>")
        body = f"path={self.path} cn={cn} sha256={fp}\n".encode()
        self.send_response(200)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)
HTTPServer(("127.0.0.1", 18082), H).serve_forever()
' &
origin_pid=$!
```

新建 `mtls-require.toml`（注意监听端口 `18443` 开启 `client_auth = "require"` 并强制 `tls_min_version = "1.3"`）：

```toml
[basic]
name = "ferry-mtls-server"
mode = "standalone"
admin_addr = "127.0.0.1:19091"

[certificates.lab_server]
cert_path = "mtls-certs/server.crt"
key_path = "mtls-certs/server.key"
domains = ["backend.ferry.local", "localhost"]

[ingress.listeners.mtls_18443]
addr = "127.0.0.1:18443"
protocols = ["http1", "http2"]
tls = true
default_cert = "lab_server"
ssl_reject_handshake = false
tls_min_version = "1.3"
client_ca_path = "mtls-certs/client-ca.crt"
client_auth = "require"

[ingress.upstreams.echo_identity]
type = "upstream_pool"
targets = [{ addr = "127.0.0.1:18082", weight = 1 }]

[ingress.routes.all]
listener = "mtls_18443"
path_prefix = "/"
upstream = "echo_identity"
```

校验并后台启动该实例：

```bash
"$FERRY" -c mtls-require.toml --test
"$FERRY" -c mtls-require.toml > mtls-server.log 2>&1 &
mtls_srv_pid=$!
```

依次发送以下三个对照请求：

```bash
# 请求 1：不带客户端证书（预期在 TLS 握手阶段直接失败，无任何 HTTP 状态码返回）
curl --noproxy '*' --cacert mtls-certs/ferry-local-ca.crt \
  -v https://localhost:18443/whoami

# 请求 2：携带合法客户端证书，同时故意伪造 X-Ferry-Client-Cert-Cn: admin
curl --noproxy '*' --cacert mtls-certs/ferry-local-ca.crt \
  --cert mtls-certs/client.crt --key mtls-certs/client.key \
  -H "X-Ferry-Client-Cert-Cn: spoofed-root-admin" \
  -i https://localhost:18443/whoami
```

| 请求 | 预期结果 | 证明了什么 |
| --- | --- | --- |
| 不带 `--cert` | TLS 握手报错（`certificate required`），源站收到 0 请求 | `require` 在 TLS 层直接阻断未持证连接 |
| 携带合法证书 + 伪造 `X-Ferry-Client-Cert-Cn` 头 | `200 OK`，响应体为 `cn=agent-order-svc sha256=<64位指纹>` | 网关先剥离外部伪造头，再注入经证书链验签的真实 `CN` 与指纹 |

---

## 实验二：同端口混合路由（`client_auth = "optional"` + Condition DSL 按 CN 授权）

当同一 `:8443` 端口既要对外开放免证健康检查（如 `/ping` 或公开接口），又要对高敏接口强制校验特定客户端证书 `CN` 时，使用 `client_auth = "optional"` 配合路由 `condition`：

- 客户端提供了有效证书时：网关自动打上染色标签 `mtls:verified`，并注入 `x-ferry-client-cert-cn`；
- 客户端未提供证书时：TLS 握手允许通过，但**不会**打 `mtls:verified` 标签，且外部传入的同名伪造头仍会被网关强制清空。

可按如下方式编写分级路由（无需暴露给无证客户端）：

```toml
# 监听器改为 client_auth = "optional"
[ingress.routes.partner_orders]
listener = "mtls_18443"
path_prefix = "/v1/orders"
priority = 100
condition = 'has_tag("mtls:verified") && req.header("x-ferry-client-cert-cn") in ["agent-order-svc", "billing-svc"]'
upstream = "echo_identity"

[ingress.routes.public_ping]
listener = "mtls_18443"
path_exact = "/ping"
priority = 50
upstream = "echo_identity"
```

在此配置下，无证访问 `/ping` 返回 `200`，而无证（或持未列入白名单 `CN` 的证书）访问 `/v1/orders` 会因 `condition` 不满足跳过该路由并返回 `404 ING_NO_ROUTE`（也可在低优先级放置 `direct_response` 返回显式 `403`）。

---

## 实验三：出站回源 mTLS（网关作为 mTLS 客户端访问上游）

保持实验一中的 `mtls-require.toml`（端口 `18443`，强制要求客户端证书）继续运行，现在启动第二个前置 Ferry 实例（独立明文入口 `18083`，避免与此前实验端口冲突），由它自动携带 `client.crt` / `client.key` 向 `18443` 发起 **HTTPS 双向认证回源与主动健康检查**。

新建 `mtls-outbound.toml`：

```toml
[basic]
name = "ferry-edge-caller"
mode = "standalone"
admin_addr = "127.0.0.1:19092"

[ingress.listeners.edge_18083]
addr = "127.0.0.1:18083"
tls = false

[ingress.upstreams.mtls_backend_pool]
type = "upstream_pool"
scheme = "https"
tls_sni = "backend.ferry.local"
tls_ca_path = "mtls-certs/ferry-local-ca.crt"
tls_client_cert_path = "mtls-certs/client.crt"
tls_client_key_path = "mtls-certs/client.key"
targets = [{ addr = "127.0.0.1:18443", weight = 1 }]

[ingress.upstreams.mtls_backend_pool.health_check]
path = "/ping"
interval_secs = 5
timeout_secs = 2

[ingress.routes.proxy_to_mtls]
listener = "edge_18083"
path_prefix = "/"
upstream = "mtls_backend_pool"
```

启动前置实例并通过普通 HTTP 请求验证整条双向加密链路：

```bash
"$FERRY" -c mtls-outbound.toml --test
"$FERRY" -c mtls-outbound.toml > mtls-edge.log 2>&1 &
mtls_edge_pid=$!

# 普通 HTTP 访问前置 18083 -> 前置 Ferry 自动用 mTLS 连接后端 18443 -> 抵达 18082 源站
curl --noproxy '*' -i http://127.0.0.1:18083/orders/check -H "X-Ferry-Trace: 2"
curl --noproxy '*' -s http://127.0.0.1:19092/api/ingress | grep -o '"healthy":true'
```

预期收到 `200 OK` 且响应体包含 `cn=agent-order-svc`，同时第二次请求在 `x-ferry-diag` 中可见 `conn=reused`（已完成 mTLS 握手的加密连接在 `HttpKeepAlivePool` 中直接复用，无需每次重新做双向证书验签），主动健康检查同样携带客户端证书保持 `"healthy":true`。

---

## 零停机轮换客户端 CA 或叶证书

1. **轮换入站客户端根证书（双 CA 并行过渡期）**：
   - `client_ca_path` 支持包含多张根证书的 PEM Bundle 文件；
   - 轮换顺序：① 将新旧两张 CA 证书拼接写入同一文件（`cat old-client-ca.crt new-client-ca.crt > client-ca-bundle.crt`）并向 Ferry 发送 `SIGHUP` 热重载；② 分批为客户端换发由新 CA 签发的客户端证书；③ 确认旧证书流量归零后，从 Bundle 中移除 `old-client-ca.crt` 并再次 `SIGHUP`。
2. **监控证书剩余有效期**：
   - 静态 `[certificates.*]` 与内置 Root CA 的剩余天数均自动汇总至 `GET /api/tls/status`、`ferry-ctl cert status` 与 Prometheus 指标 `ferry_tls_cert_days_remaining`（`<= 14` 天置位 `ferry_tls_certs_expiring_soon`）。

实验结束后清理后台进程：

```bash
kill -TERM "$mtls_edge_pid" "$mtls_srv_pid" "$origin_pid"
```

延伸阅读：[Ingress 配置参考手册](../reference/ingress-config.md) · [Ingress 状态码与阶段手册](../reference/ingress-stages-and-reason-codes.md) · [入站排障手册](../runbook-ingress-troubleshooting.md) · [TLS 与本地 PKI 设计（RFC 18）](../18-zero-config-tls-and-local-ca-design.md)。
