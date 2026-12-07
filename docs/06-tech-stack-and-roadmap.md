# 06. 技术栈选型、目录规划与演进路线

---

## 1. 技术栈选型权衡

基于四个参考项目的实践经验，核心决策在于 **数据面** 与 **控制面** 的语言及框架组合：

### 方案对比

| 维度 | 方案 A：纯 Rust 全栈（推荐） | 方案 B：Rust 数据面 + Go 控制面（混合） | 方案 C：纯 Go 全栈 |
| :--- | :--- | :--- | :--- |
| **数据面底座** | Rust + Pingora / Tokio + Quinn + Rustls/BoringSSL | Rust + Pingora / Tokio | Go `net/http` + `quic-go` + Coraza |
| **控制面底座** | Rust (Axum + Tonic gRPC + SeaORM/SQLx) | Go (Tonic/gRPC + GORM + lego ACME) | Go 全家桶 |
| **性能与内存** | 极优（无 GC 尾延迟、低内存占用） | 数据面极优，控制面开发极快 | 良好，大内存缓存与超高并发下 GC 调优成本高 |
| **生态成熟度** | 核心代理极强；ACME/云 DNS SDK 需封装 | **综合最强**：数据面极致性能 + Go 丰富的云 SDK/ACME/Coraza 生态 | 生态最全，单语言心智负担最低 |
| **单机单二进制体验** | **最佳**（真正单二进制整合全部能力） | 稍弱（单机模式若要零依赖，控制能力仍需 Rust 内置） | 极佳（类似 Gately） |

### 推荐策略：Rust 核心单二进制（Core-First），控制面按需解耦

1. **数据面与单机运行时（`ferry`）**：坚定采用 **Rust**，以 **Cloudflare Pingora**（L7 HTTP/1/2/gRPC + Socket Handover）与 **Tokio + Quinn**（L4 TCP/UDP/ProtocolMux + HTTP/3 + Escaper）构建核心引擎。
2. **权限隔离防火墙（`ferry-fw`）**：采用 **Rust**（直接通过 Netlink crate 操作 `nftables`，单二进制体积极小、零运行时依赖、内存安全）。
3. **Web 管理界面（`ferry-ui`）**：TypeScript + React/Vue + Vite（构建产物通过 `rust-embed` 编译进单机二进制，集群模式也可独立部署）。
4. **集群控制面（`ferry-control`）**：接口以 **Protobuf / gRPC** 为唯一真相源；初期可与核心同仓用 Rust（Tonic + Axum）快速统一类型，未来如果接入大量多云 SDK（30+ DNS / 对象存储 / 支付计费），也可无痛用 Go 实现兼容同一 Protobuf 契约的扩展服务。

> 注：以上为默认推荐方案，在启动代码前可根据团队语言偏好调整为纯 Go 或混合方案。

---

## 2. 推荐 Workspace 目录规划（Rust Cargo Workspace）

参考 `vicanso/pingap` 与 `VEY-OSS/vey` 的清晰 Crate 分层，避免循环依赖：

```text
ferry/
├── Cargo.toml                      # Workspace 根配置
├── README.md
├── docs/                           # 架构与 RFC 设计文档
├── proto/                          # 控制面 / Keyless / 防火墙 Protobuf 契约（对标 EdgeCommon）
├── crates/
│   ├── ferry-config/               # 统一声明式 Schema、校验器、ConfigStore (File/etcd/gRPC)、Nginx/Caddy 导入
│   ├── ferry-core/                 # 共享基础类型、RequestContext、ClientInfo、RingBuffer 实时指标
│   ├── ferry-transport/            # Listener、ProtocolMux 协议嗅探、TOA/ProxyProtocol、TLS/ACME/Keyless
│   ├── ferry-plugin/               # HttpPlugin Trait 及内置插件（Auth/RateLimit/Rewrite/Compress/Headers...）
│   ├── ferry-waf/                  # 快路径 IP/GeoIP/频控、CRS 规则引擎、JS/Captcha 挑战与自动封禁联动
│   ├── ferry-cache/                # L1 内存缓存 + L2 磁盘 KV/Range 分片缓存 + Singleflight 回源合并
│   ├── ferry-escaper/              # Escaper 抽象：UpstreamPool、Direct、ProxyChain、Route、StaticFS、S3/OSS
│   ├── ferry-proxy/                # 组装 Pingora/Tokio 运行时、ArcSwap 热重载、Socket Handover 平滑升级
│   ├── ferry-admin-api/            # 管理 REST API、内嵌静态 UI 服务、实时指标查询与路由模拟接口
│   └── ferry-control-client/       # 集群模式 gRPC 同步客户端与 LKG 本地容灾缓存
├── bin/
│   ├── ferry/                      # 主入口（单机模式 & 边缘节点模式统一二进制）
│   ├── ferry-fw/                   # 权限隔离防火墙守护进程（nftables / firewalld）
│   ├── ferry-control/              # 分布式集群控制面服务（Phase 4）
│   ├── ferry-keyless/              # Keyless TLS 私钥签名服务（Phase 4）
│   └── ferry-ctl/                  # 运维 CLI（test / reload / migrate / simulate / bench）
└── web/                            # Web 管理台前端源码（编译后可嵌入 ferry 或独立部署）
```

---

## 3. 分阶段演进路线图（Roadmap）

坚持 **“先做小而美的单机生产级内核，再横向长出安全/缓存肌肉，最后纵向生长为分布式集群”**，避免一开始就陷入 GoEdge 式的庞大控制面泥潭。

### Phase 1：MVP — 极速可控的现代反向代理（单机可用）
- **目标**：跑通 `ferry` 单二进制核心链路，具备替代 Nginx/Caddy 基础反代的能力。
- **交付项**：
  - `ferry-config`：TOML 配置解析、强校验、`ferry-ctl test` 预检。
  - `ferry-transport`：HTTP/1.1 + HTTP/2 + 自动 ACME（HTTP-01 / DNS-01）+ 真实 IP 还原（ProxyProtocol/XFF）。
  - `ferry-plugin`：插件管线框架 + 核心基础插件（Header 修改、Rewrite/Redirect、基础限流、IP 黑白名单、Gzip/Brotli/Zstd 压缩、Basic/JWT/Forward Auth）。
  - `ferry-escaper`：`upstream_pool`（负载均衡 + 健康检查）与 `static_fs`。
  - 运维能力：`ArcSwap` 内存热重载 + Socket Handover 平滑重启。

### Phase 2：All-in-One 边界体验与安全加固（对标 Gately + Pingap）
- **目标**：补齐开箱即用的单机网关体验与纵深防护能力。
- **交付项**：
  - 单端口协议复用（443 端口分流 HTTPS / SNI Proxy / SSH / 自定义 TCP）。
  - `ferry-waf`：快路径规则 + OWASP CRS 规则集支持 + CC 防护 / JS Challenge。
  - `ferry-fw`：独立权限隔离防火墙进程（Unix Socket + `nftables` Named Set 带 TTL 自动过期）。
  - 内嵌 Web 管理 UI + 15 分钟零依赖实时指标看板 + 路由匹配模拟器。
  - 内置认证门户（OIDC / TOTP / Passkey）与基础 DDNS。

### Phase 3：CDN 缓存引擎与多协议出口编排（对标 GoEdge Node + VEY）
- **目标**：具备高性能 CDN 边缘节点与企业级出口代理能力。
- **交付项**：
  - `ferry-cache`：L1 内存 + L2 磁盘分层缓存、LSM KV 元数据索引、Singleflight 回源合并、Range 大文件分片缓存、Stale-While-Revalidate。
  - 协议与出口增强：HTTP/3（QUIC）、Linux TOA 支持、TPROXY/SOCKS5、`direct_egress` / `proxy_chain` / `route_escaper` 多跳出口、S3/OSS 对象存储回源。
  - 高性能异步日志管线（JSON / ClickHouse / Loki）与 Prometheus/OTel 完整遥测。

### Phase 4：分布式集群控制面与企业安全卸载（对标 GoEdge Cluster + VEY Keyless）
- **目标**：支持数百上千节点的集中管控与高安全合规部署。
- **交付项**：
  - `ferry-control`：基于 Protobuf/gRPC 双向流的增量配置下发、节点心跳监控、全网缓存一键刷新/预热、全网恶意 IP 联动封禁。
  - 多云智能 DNS 调度（健康检查自动切换）与集中式 ACME 证书分发。
  - `ferry-keyless`：无私钥边缘 TLS 握手卸载服务。
  - 配置存储支持 etcd 与关系型数据库（PostgreSQL / MySQL），以及 Nginx / Caddy / GoEdge 配置迁移工具。

---

## 4. 下一步待确认的架构决策（Open Questions）

在正式初始化代码骨架前，建议先拍板以下 4 个问题：

1. **首选开发语言**：是否按推荐采用 **Rust（Pingora + Tokio）** 作为核心，还是优先用 **Go** 快速迭代？
2. **首期场景侧重**：Phase 1 更偏重 **轻量单机网关/反代**、**多节点自建 CDN + WAF**，还是 **企业正向/透明安全代理**？
3. **WAF 引擎路线**：是直接封装/集成 **Coraza（OWASP CRS 原生兼容）**，还是在 Rust 中构建轻量原生规则引擎？
4. **项目存放位置与初始化**：当前设计文档位于 `/opt/src/github.com/TeaOSLab/ferry`，是否需要初始化为独立 Git 仓库，并开始创建 Phase 1 的代码骨架？
