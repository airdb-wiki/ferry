# 反向代理：让请求到达上游

从[本地入门](quickstart.md)继续，保留原来的 /demo 作为对照。现在增加一个由 Python 提供静态文件的上游，观察业务请求是否真的到达源站。

## 启动独立的源站

在实验目录的另一个终端执行以下命令。仅在新建的空目录中提供实验文件，确保端口 18081 未占用。

```bash
mkdir origin
printf 'from origin\n' > origin/origin.txt
python3 -m http.server 18081 --bind 127.0.0.1 --directory origin
```

## 增加一条上游路由

在实验目录新建 `proxy.toml`，写入以下增量。它依赖原配置中的 local 监听器，不能单独启动。

```toml
[ingress.upstreams.origin]
type = "upstream_pool"
lb = "swrr"

[ingress.upstreams.origin.subclusters.lab]
targets = [{ addr = "127.0.0.1:18081", weight = 1 }]

[ingress.routes.origin]
listener = "local"
path_exact = "/origin.txt"
upstream = "origin"
```

在原 Ferry 终端执行，确保上一个 Ferry 进程已停止。

```bash
cat local.toml proxy.toml > both.toml
"$FERRY" -c both.toml --test
"$FERRY" -c both.toml
```

## 用三个请求定位问题

```bash
curl --noproxy '*' -i http://127.0.0.1:18081/origin.txt
curl --noproxy '*' -i http://127.0.0.1:18080/origin.txt
curl --noproxy '*' -i http://127.0.0.1:18080/demo
```

前两个请求均应得到 200 和 `from origin`。Python 终端应出现两次 GET。第三个请求得到 `hello from ferry`，不应增加源站记录。这比只观察 HTTP 状态码更能证明请求走了哪条路径。

在 Python 窗口按 Ctrl+C，再重复后两个请求。源站请求应失败，直接响应仍应成功。若两者都不通，先查 Ferry 监听器。若只有代理失败，核对目标地址、上游进程和超时。不要预设所有上游错误都会返回同一个状态码。

结束时停止两个进程。若要回到第一步，直接使用未改动的 local.toml。延伸阅读：[数据面](../03-data-plane-design.md) · [路由与流量治理](../07-traffic-governance-and-routing.md)。
