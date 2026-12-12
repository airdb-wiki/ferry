# 变更演练：预检、热重载与回滚

目标是验证一个可观察的变化。将 /demo 的响应改成 hello v2，再恢复原文。以下步骤只适用于独立的 Unix 实验进程。生产环境应使用部署系统管理的实例标识和发布流程。

## 建立基线

在[本地入门](quickstart.md)的终端中停止前台 Ferry，继续使用原来的 FERRY 变量。保留 local.toml 作为已知可用版本。

```bash
cp local.toml active.toml
"$FERRY" -c active.toml > ferry-lab.log 2>&1 &
ferry_pid=$!
curl --retry 3 --retry-connrefused --noproxy '*' -fsS http://127.0.0.1:18080/demo
```

确认进程属于本次实验且响应为 hello from ferry。如启动失败，应先查日志，不能继续向旧进程发送信号。

## 拒绝错误引用

```bash
sed 's/upstream = "hello"/upstream = "missing"/' local.toml > invalid.toml
"$FERRY" -c invalid.toml --test
```

预期非零退出并提示 `unknown upstream 'missing'`。到此为止，不能用失败版本替换活动文件。预检针对候选版本，线上请求仍由原配置处理。

## 切换和回退

```bash
sed 's/hello from ferry/hello v2/' local.toml > candidate.toml
"$FERRY" -c candidate.toml --test &&
  mv candidate.toml active.toml &&
  kill -HUP "$ferry_pid"
```

信号发送成功只代表已通知进程。等待重载结束，检查日志，并重新请求 /demo，确认响应变为 hello v2。若仍是旧文案，核对启动时指定的配置路径、文件读取权限和重载错误。

```bash
cp local.toml rollback.toml
"$FERRY" -c rollback.toml --test &&
  mv rollback.toml active.toml &&
  kill -HUP "$ferry_pid"
```

再次请求 /demo，确认响应恢复为 hello from ferry，再用 `kill -TERM "$ferry_pid"` 结束实验进程。保留本次日志用于比对。

这次演练仅覆盖已有监听器上的路由响应变化。更换监听地址、进程权限或端口时，应单独验证是否需要重启以及旧连接如何退出。详见[控制面与配置](../05-control-plane-and-config.md)。
