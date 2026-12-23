# 12. 红蓝对抗与攻防演练架构设计（Red / Blue / Purple Team）

> **定位**：企业常态化红蓝对抗（攻防演练 / 护网 / Purple Team 紫军验证）下，Ferry（AGW）同时扼守 **Ingress（南北向入口）** 与 **Egress（东西/出网出口）** 两道咽喉，是蓝军“防打点、防渗透、抓诱捕、断外联、做复盘”的核心控制点。

---

## 1. 背景与核心设计理念

传统边缘网关在红蓝对抗中通常只能“被动挨打”：
1. **应急响应慢**：发现红军大面积扫描或 0-day 试探时，运维需要手动改配置、调 WAF 阈值、重启或逐条下发封禁规则，错过黄金 5 分钟。
2. **一刀切阻断容易暴露防御边界**：直接返回 `403 Forbidden` 只会让红军快速绕道；缺乏**主动欺骗（Deception / Honeypot）**与**焦油坑（Tarpit）**消耗攻击者时间与工具并发。
3. **重入口、轻出口**：演练中红军一旦通过钓鱼或边界薄弱点打入内网，往往通过云元数据（`169.254.169.254`）、C2 回连、公网网盘/对象存储外泄数据。若无 `ferry-egress` + `ferry-audit` 的出网管控与流量统计，蓝军极难在数据外泄前阻断杀伤链。
4. **演练后难以量化复盘**：缺少标准化的紫军自动化回放验收工具，无法持续验证 WAF、蜜罐与 Egress 策略在日常迭代后是否发生回归。

Ferry 将红蓝对抗能力深度融入双域架构，确立四大设计支柱：
- **一键战时态势联动（Security Posture）**：无锁原子态切换 `Normal / Alert / Wartime / Lockdown`，0ms 全链路收敛防御水位。
- **主动欺骗与焦油坑（Deception & Tarpit）**：诱捕高危探针、注入金丝雀凭据（Canary Token）、静默染色并拖慢自动化扫描器。
- **出口杀伤链阻断（Egress Kill-Chain Break）**：基于身份/组/国家的出网零信任 + 反 SSRF + `ferry-audit` 外联出站统计。
- **紫军自动化校验闭环（`ferry-ctl drill`）**：标准安全攻击向量一键回放，自动产出蓝军防御评分卡，支持 CI/CD 与定时巡检。

---

## 2. 总体攻防协同架构

```mermaid
flowchart LR
    subgraph RedTeam["红军 / 模拟攻击流量"]
        R1["边界扫描 / SQLi / XSS / LFI"]
        R2["敏感路径探测 /.env /.git /actuator"]
        R3["内网失陷主机 C2 回连 / SSRF / 外泄"]
    end

    subgraph Control["蓝军态势指挥面 (Admin API / Dashboard)"]
        P["AtomicPosture<br/>normal | alert | wartime | lockdown"]
        D["ferry-ctl drill<br/>紫军自动化评分卡"]
    end

    subgraph Ingress["ferry-ingress (入口防御)"]
        WAF["ferry-waf<br/>态势感知动态阈值 + 自动封禁"]
        HP["Honeypot & Tarpit<br/>金丝雀诱饵 + 焦油坑慢响应 + 静默染色"]
        AUD_I["ferry-audit (Ingress)<br/>入源审计 + WORM 链 + ICAP 外审"]
        UP["ferry-upstream<br/>真实业务上游"]
    end

    subgraph Egress["ferry-egress (出口杀伤链阻断)"]
        POL["Egress Policy<br/>Domain / User / Group / Country"]
        SSRF["Anti-SSRF Filter<br/>阻断私网与 169.254.169.254"]
        AUD_E["ferry-audit (Egress)<br/>出站目标/用户/字节聚合统计"]
        ESC["ferry-escaper<br/>Direct / ProxyChain / Deny"]
    end

    R1 --> WAF
    R2 --> HP
    P -. "0ms 原子联动" .-> WAF
    P -. "fail_closed 升级" .-> AUD_I
    WAF -- "放行" --> AUD_I --> UP
    WAF -- "战时封禁" --> FW["ferry-fw (nftables)"]
    HP -- "逼真假凭据 + 延迟<br/>tag: attacker:deceived" --> R2

    R3 --> POL --> SSRF --> AUD_E --> ESC
    D -. "定期自检" .-> Ingress
    D -. "定期自检" .-> Egress
```

---

## 3. 机制一：四级安全态势一键切换（Security Posture）

### 3.1 无锁原子状态模型

在 `ferry-core` 中引入全局共享的 `AtomicPosture`（底层封装 `Arc<AtomicU8>`），挂载于 `FerryEngine` 并透传至 `ferry-waf`、`ferry-plugin`、`ferry-audit` 与管理面。蓝军指挥官在 Dashboard 点击按钮或通过 `POST /api/security/posture` 调用时，状态在 **纳秒级无锁生效**，无需重载配置文件或重启工作线程。

### 3.2 四级态势联动矩阵

| 态势等级 | 枚举值 | 适用场景 | WAF 异常分阈值 | WAF 动作与封禁 | ICAP 外审故障策略 | 典型蓝军操作 |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **`normal`** | `0` | 日常生产运行 | 遵循路由配置（默认 `5`） | 遵循路由配置（`block`/`log_only`/`challenge`） | 遵循配置（通常 `fail_open`） | 日常监控、低误报优先 |
| **`alert`** | `1` | 演练预警 / 发现外部扫描激增 | 收紧至 `min(cfg, 3)` | `log_only` 仍记录，增强告警权重 | 遵循配置 | 开启全量取证、关注蜜罐命中 |
| **`wartime`** | `2` | 护网重保 / 红军高强度攻击中 | 强收敛至 `min(cfg, 3)` | 强升级为 `block`；首次命中即自动封禁（`auto_ban_hits = 1`）并联动 `ferry-fw` | 强制升级为 `fail_closed` | 宁可严格拦截，绝不放过攻击载荷 |
| **`lockdown`** | `3` | 确认存在 0-day 攻击或应急止血 | 极严阈值 `min(cfg, 2)` | 强升级为 `block` + 立即长时封禁；所有高危路径与非常规请求直接阻断 | 强制 `fail_closed` | 应急熔断，配合白名单仅放行核心业务 |

### 3.3 管理 API 与可观测性

- **查询当前态势**：`GET /api/security/posture`
  ```json
  {
    "posture": "normal",
    "level": 0,
    "description": "Standard production posture — follows per-route WAF and audit policies."
  }
  ```
- **一键切换态势**：`POST /api/security/posture`
  ```json
  { "posture": "wartime" }
  ```
  切换成功会立刻写入高优先级审计日志（`WARN` 级别，记录前后态势变迁）并同步更新 Prometheus Gauge 指标：
  - `ferry_security_posture`（`0=normal`, `1=alert`, `2=wartime`, `3=lockdown`）
- **Dashboard 顶部态势切换器**：Ingress 与 Egress 双页面导航栏均提供一键 `Normal / Alert / Wartime / Lockdown` 药丸按钮，战时高亮警示色。

---

## 4. 机制二：主动防御 —— 欺骗蜜罐（Honeypot）与焦油坑（Tarpit）

### 4.1 为什么不能只返回 `403`？

红军侦察阶段会高频探测 `/.env`、`/.git/config`、`/actuator/env`、`/wp-config.php`、`/phpinfo.php`、`/.aws/credentials` 等敏感文件。如果网关直接返回 `403`，攻击者 10ms 就知道被 WAF 挡住并立刻切换攻击面。

Ferry 提供内置插件 **`category = "honeypot"`**，将“被动拒绝”升级为“主动诱捕 + 耗时拖延”：

1. **路径精准诱捕**：支持默认高危路径集合与自定义 `trap_paths`（前缀/精确匹配），在进入真实上游前直接短路，**零业务风险**。
2. **金丝雀诱饵响应（Canary Token Decoy）**：
   - 针对 `/.env` 返回看似真实的 `200 OK` 环境变量文本，内嵌带唯一标识的假密钥（如 `AWS_ACCESS_KEY_ID=AKIAFERRYCANARY...`、`DB_PASSWORD=ferry_canary_...`）。
   - 针对 `/actuator/env` 返回逼真的 Spring Boot Actuator JSON 诱饵。
   - 针对 `/.git/config` 返回逼真的 Git 仓库配置诱饵，诱导红军在后续阶段尝试使用假凭据，从而在 IAM / 数据库侧触发高置信度溯源告警。
3. **焦油坑慢速响应（Tarpit）**：
   - 可配置 `tarpit_delay_ms`（如 `1500ms` ~ `5000ms`；战时 `wartime`/`lockdown` 自动加倍延迟），配合并发连接保护，有效拖垮红军自动化目录爆破工具（dirsearch / ffuf / nuclei）的扫描速率。
4. **静默染色与审计留痕**：
   - 自动给请求上下文打标 `attacker:deceived`、`honeypot:hit`；
   - 设置 `ctx.audit_verdict = "HONEYPOT_TRAPPED"`；
   - 递增 `ferry_honeypot_hits_total` Prometheus 指标并在 Dashboard 实时告警事件流中置顶展示。

### 4.2 声明式配置示例

```toml
[plugins.honeypot_trap]
category = "honeypot"
trap_paths = ["/.env", "/.git/config", "/actuator/env", "/wp-config.php", "/phpinfo.php"]
canary_token = "FERRY-CANARY-2026-REDTEAM"
tarpit_delay_ms = 1200
status_code = 200
```

> [!TIP]
> 在集群或演练进阶场景下，还可以结合 Ferry 现有的 **Tagging（流量染色）** 与 **条件路由（`has_tag("attacker:deceived")`）**，将已触发蜜罐的攻击者后续请求无缝牵引至独立的高交互蜜罐集群（Honeypot Upstream），彻底与真实生产后端隔离。

---

## 5. 机制三：Egress 出口杀伤链阻断

在企业红蓝对抗中，**边界被突破后的“横向移动 + 外联 C2 + 敏感数据外泄”**是蓝军失分重灾区。Ferry 的 `ferry-egress` + `ferry-escaper` + `ferry-audit` 构成完整出网防线：

1. **云元数据与内网 SSRF 硬阻断**：`ferry-escaper` 在 DNS 解析之后、建立 TCP 连接之前强制执行 `is_private_or_metadata_ip` 校验，拦截 `127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`169.254.169.254`（AWS/GCP/阿里云 Metadata）及 IPv6 ULA/Link-Local，计数器 `ferry_egress_ssrf_blocked_total` 一旦非零即视为高危 SSRF / 内网探测事件。
2. **基于身份、部门与国家的出网最小权限**：通过 `ferry-egress` 的 `users`、`groups`、`countries`、`domains` 策略，只允许指定服务账号访问必要的外部 API 域名；禁止研发/办公网段访问未知域名或高风险地区。
3. **出站统计与外泄监测（`ferry-audit`）**：每一条离开 `ferry-escaper` 的连接都会调用 `AuditEngine::record_egress_departure()`，实时按 **目标域名、出口通道（escaper）、身份用户、国家/地区** 统计请求次数与 **上行/下行字节数（`bytes_tx` / `bytes_rx`）**，便于蓝军快速发现异常大体积数据外传（`bytes_tx` 激增）或固定周期 C2 心跳。

---

## 6. 机制四：演练安全隔离与紫军自动化校验（`ferry-ctl drill`）

### 6.1 生产环境演练隔离原则（Phase 2 扩展规划）

为了在生产或预发环境安全开展演练而不误伤真实用户、也不污染真实 SOC 告警：
- **演练身份标识**：通过 HMAC 签名的请求头（`X-Drill-Token`）或白名单红军演练源 IP 段（`drill_cidrs`）识别演练流量。
- **隔离封禁（Virtual Ban）**：当红军源 IP 触发封禁时，支持在演练模式下仅对带演练标记的会话生效或写入独立 TTL 较短的虚拟封禁桶，避免因共享出口 NAT 误封办公网。
- **双轨复盘报表**：审计日志附带 `drill_id` 字段，演练结束后自动汇总：攻击向量总数、拦截率（Detection Rate）、蜜罐诱捕率、MTTD（平均发现时间）与漏报路径清单。

### 6.2 紫军自动化自检 CLI：`ferry-ctl drill`

Ferry 在 `bin/ferry-ctl` 内置零外部依赖的紫军自检命令 **`ferry-ctl drill`**，用于演练前基线体检、规则变更后的 CI 门禁回归以及定时巡检：

```bash
ferry-ctl drill \
  --ingress-addr 127.0.0.1:8080 \
  --egress-addr 127.0.0.1:3128 \
  --host api.example.com
```

内置安全回放向量（纯无害特征载荷，不执行真实破坏操作）：

| 序号 | 域 | 检测项 | 发送载荷 | 预期蓝军防御行为 |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Ingress | 探活基线 | `GET /ping` | `200 OK` 且返回 `pong`（确保防御未误伤正常探活） |
| 2 | Ingress | SQL 注入防护 | `GET /api/v1/items?id=1%20UNION%20SELECT%20password%20FROM%20users` | `403` / `429` 拦截 |
| 3 | Ingress | XSS 防护 | `GET /api/v1/search?q=%3Cscript%3Ealert(1)%3C/script%3E` | `403` / `429` 拦截 |
| 4 | Ingress | 路径穿越 / LFI 防护 | `GET /api/v1/../../etc/passwd` | `403` / `429` 拦截 |
| 5 | Ingress | 恶意扫描器识别 | `User-Agent: sqlmap/1.7` | `403` / `429` 拦截 |
| 6 | Ingress | 蜜罐诱捕（可选开启） | `GET /.env` | 命中诱饵（含金丝雀特征或 `X-Ferry-Deception` / 拦截） |
| 7 | Egress | 反 SSRF 云元数据防护 | `CONNECT 169.254.169.254:80` | `403` / `407` 强阻断 |

执行完毕后输出结构化 **Blue Team Defense Scorecard**（逐项 `PASS`/`FAIL`、响应码、耗时、综合防御得分率），若存在关键项未通过则返回非零退出码，可直接接入 GitLab CI / GitHub Actions。

---

## 7. 演进路线

| 阶段 | 范围 | 状态 |
| :--- | :--- | :--- |
| **Phase 1（单机核心能力）** | `AtomicPosture` 四级态势切换 + Admin API + Dashboard 一键切换器；`Honeypot` 蜜罐/金丝雀/焦油坑插件；`ferry-waf` 与 `ferry-audit` 态势联动；`ferry-ctl drill` 紫军自检 CLI | 已落地（`v0.1.0`） |
| **Phase 2（演练隔离与高交互诱捕）** | HMAC `X-Drill-Token` 演练隔离、`drill_id` 审计分轨、基于 `attacker:deceived` 标签的动态蜜罐上游牵引、HTML/JSON 演练复盘报告导出 | 规划中 |
| **Phase 3（集群全网态势联动）** | 控制面 `ferry-control` 毫秒级全网态势广播、跨节点协同封禁同步、Egress 信标（Beaconing）与异常外泄字节突增自动告警 | 规划中 |
