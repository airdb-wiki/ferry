# 本地入门：跑通第一条路由

先让 Ferry 在本机直接返回一段文本。这样无需数据库、域名、证书或外部服务，就能把监听、路由和管理面分开验证。

## 准备

在 [Ferry 源码仓库](https://github.com/airdb/ferry)根目录编译，文档仓库本身没有 Cargo 工程。以下示例使用 Unix 终端、Rust 工具链和 curl。已安装 Ferry 的读者可将 FERRY 设为可执行文件的绝对路径。

```bash
cargo build --bin ferry
FERRY="$PWD/target/debug/ferry"
"$FERRY" --version
mkdir -p ferry-lab
cd ferry-lab
```

在实验目录新建 `local.toml`。端口仅绑定本机，使用前确认 18080、19090 空闲。示例未配置管理面认证，不要改成公网监听。

```toml
[basic]
name = "ferry-lab"
mode = "standalone"
admin_addr = "127.0.0.1:19090"

[ingress.listeners.local]
addr = "127.0.0.1:18080"
protocols = ["http1"]
tls = false

[ingress.upstreams.hello]
type = "direct_response"
status = 200
content_type = "text/plain"
body = "hello from ferry\n"

[ingress.routes.demo]
listener = "local"
path_exact = "/demo"
upstream = "hello"
```

## 先校验，再启动

```bash
"$FERRY" -c local.toml --test
"$FERRY" -c local.toml
```

预检成功会显示配置有效以及监听器、路由、上游等对象的数量。它不会验证端口是否空闲。保持进程运行，在另一个终端分别请求三个地址。

```bash
curl --noproxy '*' -i http://127.0.0.1:19090/ping
curl --noproxy '*' -i http://127.0.0.1:18080/demo
curl --noproxy '*' -i http://127.0.0.1:18080/demo/
```

| 请求 | 预期结果 | 证明了什么 |
| --- | --- | --- |
| 管理端口 /ping | 200，pong | 管理面能响应 |
| 业务端口 /demo | 200，hello from ferry | 路由命中，直接响应生效 |
| 业务端口 /demo/ | 404，未命中路由 | 精确匹配区分尾斜杠 |

第三个请求的 404 是预期结果。若第二个请求也失败，先确认请求端口和路径，再按[入站排障手册](../runbook-ingress-troubleshooting.md)检查。三个结果都符合预期后，回到启动窗口按 Ctrl+C 停止进程。

**下一步**：[接入真实上游](reverse-proxy.md)或[演练配置回滚](reload.md)。后续实验沿用此目录及 FERRY 变量。

本例使用本地 `ferry 0.1.0` 二进制验证。其他版本请将预检输出与本机版本一并记录。
