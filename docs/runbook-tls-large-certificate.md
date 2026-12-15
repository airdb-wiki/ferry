# TLS 大体积证书排查与架构影响分析（以 `ads.alibaba.com` 为例）

## 1. 现象与核心结论

在排查线上代理或探测特定 CDN 节点（例如阿里云节点 `47.246.173.42`）的 `ads.alibaba.com` 证书时，执行 OpenSSL 探测会输出极长的内容：

```bash
openssl s_client -connect 47.246.173.42:443 -servername ads.alibaba.com -showcerts
```

**核心结论：**
**完全正常。** `ads.alibaba.com` 接入了阿里系全局 CDN 调度网络，其节点下发的证书是典型的**共享多域名（SAN）证书**，单次 TLS 握手下发的证书链体积在 **10 KB ~ 30 KB** 之间属于正常现象，并非异常配置或攻击行为。

---

## 2. `ads.alibaba.com` 的 DNS 解析与调度链路梳理

理解该域名证书体积大的前提，是理清它的 DNS 解析架构：

### 2.1 典型解析路径（CNAME 链式调度）

`ads.alibaba.com` 并非直接通过 `A` 记录绑定单一源站 IP，而是通过多层 `CNAME` 委托给阿里云全局负载均衡（GSLB / CDN）进行就近调度：

```text
ads.alibaba.com
  │  (CNAME: 业务域名指向 CDN 加速域名)
  ▼
ads.alibaba.com.w.alikunlun.com  (或 *.gds.alibabadns.com / *.alicdn.com)
  │  (GSLB 智能解析：根据客户端 LocalDNS/EDNS 所在运营商与地理位置调度)
  ▼
47.246.173.42  (A 记录：阿里云国际/边缘 CDN 节点，AS45102 / Alibaba Cloud)
```

### 2.2 为什么这个 DNS 架构会导致证书非常大？

1. **边缘节点高密度复用（多租户共享 IP）**：调度终点 `47.246.173.42` 是阿里云 CDN 的边缘接入节点（Edge POP），同一组 Anycast/VIP 节点需要同时承载阿里系海量业务（如 `*.alibaba.com`、`*.aliexpress.com`、`*.alicdn.com`、`*.taobao.com` 等）。
2. **减少证书管理开销**：虽然现代 TLS 支持通过 SNI（Server Name Indication）按域名动态匹配证书，但为了降低边缘节点内存占用、提高 TLS 握手缓存命中率并简化证书自动续签流程，CDN 厂商会将同一批边缘集群上的**数十至数百个关联域名打包签发在同一张超级 SAN 证书中**。

---

## 3. 技术原理解析与客户端兼容性核验

### 3.1 客户端硬性体积上限核验

不同语言和 TLS 实现库对单条握手消息（`Certificate` 消息）的缓冲区上限有严格限制：

| TLS 库 / 语言 | 默认单条握手消息上限 | 源码 / 官方文档依据 | 超限表现 |
| :--- | :--- | :--- | :--- |
| **Go (`crypto/tls`)** | **64 KB**（65,536 Bytes） | `crypto/tls/common.go` 中硬编码常量 `maxHandshake = 65536`（协议理论上限为 16 MB） | 握手直接失败，报错 `tls: handshake message of length X bytes exceeds maximum of 65536 bytes` |
| **Rust (`rustls`)** | **64 KB**（65,535 Bytes） | `rustls` 的 `HandshakeDeframer` / `MAX_HANDSHAKE_SIZE`（`0xffff`）硬编码限制为 64 KB（防内存耗尽 DoS 保护）；支持 RFC 8879 证书压缩（需显式配置 `CertDecompressor`，默认未开启） | 握手直接失败，返回错误 `Error::InvalidMessage(InvalidMessage::HandshakePayloadTooLarge)` |
| **Rust (`openssl` / `native-tls`)** | **100 KB**（OpenSSL） | `rust-openssl` 底层直接绑定系统 OpenSSL/BoringSSL；`native-tls` 仅在 Linux 上调用 OpenSSL（Windows/macOS 分别调用 SChannel/SecureTransport，不受 OpenSSL 100 KB 默认值约束） | 继承底层库表现，OpenSSL 报 `SSL_R_EXCESSIVE_MESSAGE_SIZE` |
| **OpenSSL (C/C++)** | **100 KB**（102,400 Bytes） | `SSL_CTX_set_max_cert_list()` 默认配置（16 位 DOS 平台为 30 KB） | 握手直接失败，报错 `SSL_R_EXCESSIVE_MESSAGE_SIZE` |

> **核验结论**：`ads.alibaba.com` 的证书链（10 KB ~ 30 KB）远低于 Go / `rustls`（64 KB）以及 OpenSSL / `rust-openssl`（100 KB）的默认阈值，在协议解析层面完全安全。此外，若客户端显式启用了 **RFC 8879（Certificate Compression）**（如现代浏览器、BoringSSL 或配置了 Brotli/Zlib 解压器的 `rustls`），且 CDN 节点开启了 Brotli 证书压缩，实际网络传输的握手字节数还会进一步大幅减小。

### 3.2 网络传输层面的潜在风险（弱网与 MTU 异常）

虽然协议栈支持，但大体积证书在特定网络环境下会放大链路问题：

- **多包拆分与额外 RTT**：常规单域名证书（约 3 KB ~ 4 KB）仅需 3 个 TCP 报文即可传输完毕；而 `ads.alibaba.com` 这类 20 KB ~ 30 KB 的证书需要拆分为 **15 ~ 20 个**满载 MSS（通常为 1460 Bytes）的 TCP 分段。若超过服务端初始拥塞窗口（如 Linux 默认的 `initcwnd=10`），将额外引入至少 1 个 RTT 的等待延迟。
- **PMTU 黑洞（Path MTU Discovery Blackhole）与丢包敏感**：如果代理出口隧道存在 MTU 配置偏小且禁用了 ICMP Fragmentation Needed 报文，小包（TCP `SYN`、TLS `ClientHello`）能够正常通过，但 `47.246.173.42` 回传的满载大包（`ServerHello` + `Certificate`）会被中间设备静默丢弃或反复重传，最终在业务侧表现为 **TLS 握手超时**。

### 3.3 对 `ferry`（Rust 实现）TLS 拦截架构的影响

`ferry` 是基于 Rust 开发的双域边缘网关与安全代理平台，底层 TLS 协议栈采用纯 Rust 的 `rustls`（`ring`）。在开启 Egress Selective MITM 时，连接被拆分为**上游（Proxy ↔ Upstream）**和**下游（Client ↔ Proxy）**两段：

- **上游连接**：`ferry` 使用 `rustls` 客户端与上游（如 `47.246.173.42:443`）建连，单条握手消息硬上限为 **64 KB（65,535 Bytes）**（默认未开启 RFC 8879 证书压缩）。对于 `ads.alibaba.com` 这类 10 KB ~ 30 KB 的共享 SAN 证书在协议层面可正常通过，但仍受上述多包 RTT 与出口链路 MTU 的影响。
- **下游连接**：在获取上游目标 `ServerName`（即 `ads.alibaba.com`）后，`ferry-tls`（`fake-cert-gen.rs`）会基于本地 Root CA 动态签发一张**仅包含目标单域名的轻量伪造证书**返回给客户端。**不会**将上游包含数百个 SAN 的超大证书透传给客户端，因此对下游侧（包括使用 `rustls` 或 Go 的下游客户端）的握手性能和兼容性无任何负面影响。

---

## 4. `ads.alibaba.com` 端到端标准排查示例

在日常运维或排查类似“特定 CDN 域名 TLS 握手慢/超时”问题时，可按以下四步完整验证：

### 第一步：验证 DNS 调度与 CNAME 链路

确认当前环境解析到的 CDN 节点 IP 是否正常，以及 CNAME 是否指向阿里云调度域名：

```bash
dig +short ads.alibaba.com
# 预期输出示例：
# ads.alibaba.com.w.alikunlun.com.
# 47.246.173.42
```

### 第二步：查看颁发者并统计证书包含的 SAN 域名数量

确认证书颁发者，并核实证书体积大是否由共享 CDN 的多域名列表引起（以下 `47.246.173.42` 为示例边缘 IP，实际排查请替换为第一步解析结果）：

```bash
# 1) 查看主题与颁发者
openssl s_client -connect 47.246.173.42:443 -servername ads.alibaba.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer

# 2) 统计 SAN 域名数量（查看前 20 个可将 | wc -l 替换为 | head -n 20）
openssl s_client -connect 47.246.173.42:443 -servername ads.alibaba.com </dev/null 2>/dev/null \
  | openssl x509 -noout -ext subjectAltName | grep -o "DNS:[^,]*" | wc -l
```

### 第三步：测量 TLS 握手读取总字节数与校验状态

使用 `</dev/null` 防止 `s_client` 阻塞等待标准输入，直接观察服务端握手读取字节总量（含 `ServerHello`、证书链等握手消息，其中证书链占绝大部分）和校验结果：

```bash
openssl s_client -connect 47.246.173.42:443 -servername ads.alibaba.com </dev/null 2>&1 \
  | grep -E "SSL handshake has read|Verify return code"
```

**健康判断标准：**

- `SSL handshake has read XXXX bytes`：数值在 `5000` ~ `35000` 之间（即 5 KB ~ 35 KB）。
- `Verify return code: 0 (ok)`：证书链完整且受系统根证书信任。

### 第四步：排查出口链路 MTU / 大包丢包问题

若第三步耗时过长甚至超时，可通过带 DF（Don't Fragment）标志的 `ping` 对比小包与满载大包的连通性，排除隧道丢大包问题：

```bash
# 1) 先用小包确认节点允许 ICMP Echo（部分 CDN 节点会直接禁 ping）
ping -M do -s 64 -c 4 47.246.173.42

# 2) 再测试 1472 字节负载（加上 20B IP头 + 8B ICMP头 = 1500B 标准 MTU）
# 若小包通、大包不通，即可确认存在 PMTU 黑洞，可二分缩小 -s 定位实际路径 MTU
ping -M do -s 1472 -c 4 47.246.173.42
```

*(注：macOS 下对应参数将 `-M do` 替换为 `-D`，如 `ping -D -s 1472 -c 4 47.246.173.42`)*

---

## 附录：实测 SAN 域名列表样本

```text
# 示例域名 ads.alibaba.com
$ openssl s_client -connect 47.246.173.42:443 -servername ads.alibaba.com </dev/null 2>/dev/null \
  | openssl x509 -noout -text | grep dns -i
DNS:*.alibaba.com,
DNS:gw.api.alibaba.com,
DNS:m.dutch.alibaba.com,
DNS:m.indonesian.alibaba.com,
DNS:service.blue.alibaba.com,
DNS:*.10e.alibaba-inc.com,
DNS:*.4.alibaba-inc.com,
DNS:*.aas-ehp-data-service.amap.com,
DNS:*.ad.alibaba-inc.com,
DNS:*.ade.taobao.org,
DNS:*.admin.alibaba.com,
DNS:*.admin.shejijia.com,
DNS:*.ae.alibaba-inc.com,
DNS:*.agtech-develop.cn,
DNS:*.ai.alibaba.com,
DNS:*.aicloud.alibaba.com,
DNS:*.aid.alibaba.com,
DNS:*.ailabs.alibaba.com,
DNS:*.algo-serverless.cainiao-inc.com,
DNS:*.ali-health.com,
DNS:*.alicom-mcm.alibaba-inc.com,
DNS:*.aliexpress.alibaba.com,
DNS:*.alihealth.alibaba-inc.com,
DNS:*.alijk.com,
DNS:*.alimebot.alibaba.com,
DNS:*.alinode-pre.alibaba-inc.com,
DNS:*.alinode.alibaba-inc.com,
DNS:*.alipay.keruyun.com,
DNS:*.alipsports.alibaba-inc.com,
DNS:*.alisports.alibaba.com,
DNS:*.alitalk.alibaba.com,
DNS:*.alivecdn.com,
DNS:*.aliwx.alibaba.com,
DNS:*.aliyundrive.com,
DNS:*.alsc.alibaba.com,
DNS:*.alsc.ele.me,
DNS:*.alta.elenet.me,
DNS:*.alwx.alibaba.com,
DNS:*.amap.alibaba-inc.com,
DNS:*.ams.taobao.org,
DNS:*.analysis.alibaba.com,
DNS:*.apollo.alibaba.com,
DNS:*.apsaraun.com,
DNS:*.arabic.alibaba.com,
DNS:*.arrival.sm.cn,
DNS:*.art.alibaba.com,
DNS:*.ascp.alibaba.com,
DNS:*.ascp.hemaos.com,
DNS:*.asi.yushanfang.com,
DNS:*.atom-polymer.alibaba-inc.com,
DNS:*.auto-rtti.amap.com,
DNS:*.b.keruyun.com,
DNS:*.baidu.keruyun.com,
DNS:*.bcp.alibaba-inc.com,
DNS:*.bid.cainiao.com,
DNS:*.bifrost.alibaba-inc.com,
DNS:*.bops.alibaba.com,
DNS:*.botframework.alibaba.com,
DNS:*.bpaas.alibaba-inc.com,
DNS:*.brain.alibaba-inc.com,
DNS:*.budao.alibaba-inc.com,
DNS:*.buyermaket.alibaba.com,
DNS:*.c2m.alibaba-inc.com,
DNS:*.cacheadmin.taobao.org,
DNS:*.cangjie-test.alibaba-inc.com,
DNS:*.car.amap.com,
DNS:*.cashier.keruyun.com,
DNS:*.cc-schedule.alibaba-inc.com,
DNS:*.cdnfc.alibaba-inc.com,
DNS:*.cdnsreportal.alibaba-inc.com,
DNS:*.center.opens.alios.cn,
DNS:*.cf.alibaba-inc.com,
DNS:*.cgame.alibaba.com,
DNS:*.chaoniu.alibaba-inc.com,
DNS:*.chaos.alibaba-inc.com,
DNS:*.china.alibaba.com,
DNS:*.chinasuppliers.alibaba.com,
DNS:*.chinese.alibaba.com,
DNS:*.client.alibaba.com,
DNS:*.cloud-ide.alibaba-inc.com,
DNS:*.cloud.alibaba.com,
DNS:*.cloudavn.zebred.com,
DNS:*.cloudgame.alibaba-inc.com,
DNS:*.cloudsinger.alibaba-inc.com,
DNS:*.cmc.cainiao.com,
DNS:*.cmns.yunos-inc.com,
DNS:*.cmt.sm.cn,
DNS:*.cntec.cainiao.com,
DNS:*.como.alibaba-inc.com,
DNS:*.company.alibaba.com,
DNS:*.cone.alibaba-inc.com,
DNS:*.content.alibaba-inc.com,
DNS:*.corona-web.alibaba-inc.com,
DNS:*.corp.alibaba-inc.com,
DNS:*.corp.taobao.org,
DNS:*.coverage.alibaba-inc.com,
DNS:*.creation.alibaba.com,
DNS:*.crm.alibaba.com,
DNS:*.crm.koubei.com,
DNS:*.crmweb.alibaba.com,
DNS:*.cro.alibaba-inc.com,
DNS:*.cs.shejijia.com,
DNS:*.cse.alibaba-inc.com,
DNS:*.cus.dingtalk.com,
DNS:*.customize.alibaba.com,
DNS:*.cw-inbound.cainiao.com,
DNS:*.d.alibaba.com,
DNS:*.daisy.alibaba.com,
DNS:*.damo.alibaba.com,
DNS:*.data.taobao.org,
DNS:*.datav-app.alibaba-inc.com,
DNS:*.datax.alibaba-inc.com,
DNS:*.dayu.alibaba.com,
DNS:*.dazlogistics-mm.com,
DNS:*.dazlogistics-np.com,
DNS:*.dazlogistics.com.bd,
DNS:*.dazlogistics.lk,
DNS:*.dazlogistics.pk,
DNS:*.de.alibaba-inc.com,
DNS:*.delivery.quality.alibaba-inc.com,
DNS:*.delivery.report.alibaba-inc.com,
DNS:*.developers.alios.cn,
DNS:*.dg-work.cn,
DNS:*.diamond.alibaba-inc.com,
DNS:*.dingding.xin,
DNS:*.directory.alibaba.com,
DNS:*.dlportal-mm.com,
DNS:*.dlportal-np.com,
DNS:*.dlportal.com.bd,
DNS:*.dlportal.lk,
DNS:*.dlportal.pk,
DNS:*.dm.alibaba-inc.com,
DNS:*.dm.taobao.org,
DNS:*.do.elenet.me,
DNS:*.dolphin.alimama.com,
DNS:*.download.alibaba.com,
DNS:*.drds-histore-manager.alibaba.com,
DNS:*.dryrun.alibaba-inc.com,
DNS:*.drzpcb.alibaba.com,
DNS:*.dwms.cainiao.com,
DNS:*.e2d.alibaba.com,
DNS:*.edi.alibaba.com,
DNS:*.edi.hemaos.com,
DNS:*.ei.alibaba.com,
DNS:*.eiworkspace.com,
DNS:*.ele-finnet.alibaba.com,
DNS:*.ele.alibaba.com,
DNS:*.en.alibaba.com,
DNS:*.enasa.alibaba-inc.com,
DNS:*.engine.alibaba-inc.com,
DNS:*.erp.keruyun.com,
DNS:*.f2e.alibaba-inc.com,
DNS:*.faas.elenet.me,
DNS:*.fbi.alibaba.com,
DNS:*.fe.uczzd.cn,
DNS:*.finance.alibaba.com,
DNS:*.find.alibaba-inc.com,
DNS:*.finnet.alibaba.com,
DNS:*.fita.alibaba.com,
DNS:*.fm.alibaba.com,
DNS:*.french.alibaba.com,
DNS:*.friday123.alibaba-inc.com,
DNS:*.fs-proxy.alibaba-inc.com,
DNS:*.fx.alibaba.com,
DNS:*.gateway.koubei.com,
DNS:*.gdb.amap.com,
DNS:*.gds.alibaba-inc.com,
DNS:*.gds.alibaba.com,
DNS:*.gds.amap.com,
DNS:*.german.alibaba.com,
DNS:*.ggp.alibaba-inc.com,
DNS:*.global.alibaba-inc.com,
DNS:*.goc-ding-isv.alibaba-inc.com,
DNS:*.goc.alibaba-inc.com,
DNS:*.goofish.com,
DNS:*.gov-deliver.alibaba-inc.com,
DNS:*.gov-devops.alibaba.com,
DNS:*.gray.amap.com,
DNS:*.green.alibaba-inc.com,
DNS:*.gts-x.alibaba.com,
DNS:*.gts.work,
DNS:*.guobei.alibaba.com,
DNS:*.h.alibaba.com,
DNS:*.halo.alibaba-inc.com,
DNS:*.hangzhou.myalicdn.com,
DNS:*.hanoi.alibaba-inc.com,
DNS:*.hbase.alibaba-inc.com,
DNS:*.hdfs.amap.com,
DNS:*.heartbeat.alibaba.com,
DNS:*.hebrew.alibaba.com,
DNS:*.hindi.alibaba.com,
DNS:*.holoweb.alibaba-inc.com,
DNS:*.homelab.alibaba-inc.com,
DNS:*.hospital.ali-health.com,
DNS:*.hr.cainiao.com,
DNS:*.huichuan.sm.cn,
DNS:*.huikuanbao.alibaba.com,
DNS:*.hz-productposting.alibaba.com,
DNS:*.icbu-uic-ops.alibaba-inc.com,
DNS:*.icbu.alibaba.com,
DNS:*.idcenvinspect.alibaba-inc.com,
DNS:*.idst-open.alibaba.com,
DNS:*.iflow.sm.cn,
DNS:*.importer.alibaba.com,
DNS:*.impp.alibaba-inc.com,
DNS:*.inc.alibaba.com,
DNS:*.india.alibaba.com,
DNS:*.inner.alicdn.com,
DNS:*.insights.alibaba.com,
DNS:*.inspection.alibaba.com,
DNS:*.instar.elenet.me,
DNS:*.invoice.alibaba.com,
DNS:*.iot.aligenie.com,
DNS:*.iot.cainiao.com,
DNS:*.irs.alibaba-inc.com,
DNS:*.italian.alibaba.com,
DNS:*.japanese.alibaba.com,
DNS:*.keruyun.com,
DNS:*.koala-id.alibaba-inc.com,
DNS:*.koala-sg.alibaba-inc.com,
DNS:*.korean.alibaba.com,
DNS:*.kun-sit.ejoy.com,
DNS:*.kun.ejoy.com,
DNS:*.labs.alibaba-inc.com,
DNS:*.lakers.hupan.com,
DNS:*.lazadapcb.alibaba.com,
DNS:*.lena.alibaba-inc.com,
DNS:*.loginx.alibaba.com,
DNS:*.loginx.cainiao-inc.com,
DNS:*.loginx.cainiao.com,
DNS:*.lsy.alibaba.com,
DNS:*.m.alibaba.com,
DNS:*.m.en.alibaba.com,
DNS:*.m.fm.alibaba.com,
DNS:*.m.trustpass.alibaba.com,
DNS:*.manager.amap.com,
DNS:*.masp.alibaba-inc.com,
DNS:*.master.alibaba-inc.com,
DNS:*.mcu.alibaba.com,
DNS:*.mds.alibaba.com,
DNS:*.mechanism.alibaba-inc.com,
DNS:*.media.alimama.com,
DNS:*.message.amap.com,
DNS:*.metric-gateway.alibaba.com,
DNS:*.mid.ejoy.com,
DNS:*.mini.alibaba.com,
DNS:*.miniapp.alibaba-inc.com,
DNS:*.model-construction2.alibaba-inc.com,
DNS:*.monitor.dingtalk.com,
DNS:*.mos.alibaba.com,
DNS:*.mw.alibaba-inc.com,
DNS:*.my.alibaba.com,
DNS:*.myalicdn.com,
DNS:*.nb.cainiao-inc.com,
DNS:*.nls-domo.alibaba-inc.com,
DNS:*.notebook.alibaba-inc.com,
DNS:*.notebook1.alibaba-inc.com,
DNS:*.o2o.ele.me,
DNS:*.o2oclick.alibaba.com,
DNS:*.offer.alibaba.com,
DNS:*.ok.alibaba-inc.com,
DNS:*.olympic.alimebot.com,
DNS:*.omni.alibaba-inc.com,
DNS:*.oms.hemaos.com,
DNS:*.one-voice-platform.alibaba-inc.com,
DNS:*.onebox.alibaba-inc.com,
DNS:*.oneops.alibaba-inc.com,
DNS:*.onepub.alibaba-inc.com,
DNS:*.onesite.alibaba.com,
DNS:*.online.alibaba.com,
DNS:*.open.alimama.com,
DNS:*.opens.alios.cn,
DNS:*.opensearch-cn-shanghai-in.alibaba-inc.com,
DNS:*.operation.alibaba-inc.com,
DNS:*.orch.alibaba.com,
DNS:*.orchestration.alibaba.com,
DNS:*.orchestrator.alibaba.com,
DNS:*.orion-api.sm.cn,
DNS:*.oversea.amap.com,
DNS:*.package.alibaba-inc.com,
DNS:*.partner.keruyun.com,
DNS:*.pay.keruyun.com,
DNS:*.philstone.client.alibaba-inc.com,
DNS:*.philstone.server.alibaba-inc.com,
DNS:*.photostore-admin.yunos.com,
DNS:*.piao.cn,
DNS:*.piao.com.cn,
DNS:*.pinpoint.alibaba-inc.com,
DNS:*.platform.cainiao.com,
DNS:*.porschemaster.alibaba-inc.com,
DNS:*.portuguese.alibaba.com,
DNS:*.ppc.alibaba.com,
DNS:*.pre-chaos.alibaba-inc.com,
DNS:*.pre-corona-web.alibaba-inc.com,
DNS:*.pre-seller.fliggy.com,
DNS:*.pre-test.alibaba-inc.com,
DNS:*.pre.ele.me,
DNS:*.prepub.alibaba.com,
DNS:*.prepub.ele.me,
DNS:*.preview.alibaba.com,
DNS:*.product.alibaba-inc.com,
DNS:*.productdict.alibaba.com,
DNS:*.profile.alibaba.com,
DNS:*.proxy.sm.cn,
DNS:*.pts.alibaba.com,
DNS:*.qatool.amap.com,
DNS:*.qd.alibaba.com,
DNS:*.qookkagames.com,
DNS:*.quark.alibaba.com,
DNS:*.quark.cn,
DNS:*.rec.alibaba.com,
DNS:*.recmd.alibaba.com,
DNS:*.resources.alibaba.com,
DNS:*.rest.alibaba.com,
DNS:*.rfq.alibaba.com,
DNS:*.riskflow.alibaba-inc.com,
DNS:*.roadline.amap.com,
DNS:*.rtp.alibaba.com,
DNS:*.ru-inc.cainiao.com,
DNS:*.ru.cainiao-inc.com,
DNS:*.russian.alibaba.com,
DNS:*.sa.alibaba.com,
DNS:*.sec-ops.alibaba.com,
DNS:*.security.alibaba.com,
DNS:*.seenew.alibaba-inc.com,
DNS:*.seller.fliggy.com,
DNS:*.shadow-caijing.alibaba-inc.com,
DNS:*.shield-alisports.alibaba-inc.com,
DNS:*.shippingma.alibaba.com,
DNS:*.shishike.com,
DNS:*.shujupie.com,
DNS:*.skywalker-manager.alibaba-inc.com,
DNS:*.sm.alibaba.com,
DNS:*.solar-id.alibaba-inc.com,
DNS:*.solar-sg.alibaba-inc.com,
DNS:*.solr.yunos-inc.com,
DNS:*.solr.yunos.com,
DNS:*.sourcing.alibaba.com,
DNS:*.sp.sm.cn,
DNS:*.sp.yisou.com,
DNS:*.sp2.sm.cn,
DNS:*.spanish.alibaba.com,
DNS:*.sqlflow.alibaba-inc.com,
DNS:*.staging-sg.alibaba-inc.com,
DNS:*.static.keruyun.com,
DNS:*.structure.alibaba-inc.com,
DNS:*.studio.alibaba-inc.com,
DNS:*.surge.alibaba.com,
DNS:*.t.alibaba.com,
DNS:*.tae.taobao.org,
DNS:*.tag.xiami.com,
DNS:*.taohuazg.com,
DNS:*.tbpw.alibaba-inc.com,
DNS:*.tdum.alibaba.com,
DNS:*.teamix.alibaba-inc.com,
DNS:*.telematics.alibaba.com,
DNS:*.telematics.amap.com,
DNS:*.test1.alibaba-inc.com,
DNS:*.testaone.alibaba-inc.com,
DNS:*.thai.alibaba.com,
DNS:*.themis.alibaba-inc.com,
DNS:*.thor.amap.com,
DNS:*.tiddo.alibaba-inc.com,
DNS:*.tinya1.cn,
DNS:*.tiyan.plus,
DNS:*.tools.elenet.me,
DNS:*.touch.umeng.com,
DNS:*.tpp.taobao.org,
DNS:*.tq-meta.alibaba-inc.com,
DNS:*.translate.alibaba-inc.com,
DNS:*.trustpass.alibaba.com,
DNS:*.tsp.alibaba-inc.com,
DNS:*.tuipre.alibaba.com,
DNS:*.turkish.alibaba.com,
DNS:*.tvos.alibaba.com,
DNS:*.uat-caijing.alibaba-inc.com,
DNS:*.umstest.hemaos.com,
DNS:*.unicorn.alibaba.com,
DNS:*.union.alibaba.com,
DNS:*.university.alibaba-inc.com,
DNS:*.ups.alibaba-inc.com,
DNS:*.upush.umeng.com,
DNS:*.us.alibaba.com,
DNS:*.vertical.freshhema.com,
DNS:*.video.alibaba.com,
DNS:*.vidmagic.alibaba-inc.com,
DNS:*.vietnamese.alibaba.com,
DNS:*.vip.alibaba.com,
DNS:*.vipprod.alibaba.com,
DNS:*.virtual.alibaba-inc.com,
DNS:*.vmac.yunos.com,
DNS:*.vs.cainiao-inc.com,
DNS:*.vscode.alibaba-inc.com,
DNS:*.w.alibaba-inc.com,
DNS:*.waimai.alibaba-inc.com,
DNS:*.wap.alibaba.com,
DNS:*.wap2.alibaba.com,
DNS:*.wapa.alibaba.com,
DNS:*.wapseo.alibaba.com,
DNS:*.web.taobao.org,
DNS:*.weixin.keruyun.com,
DNS:*.weixin.static.keruyun.com,
DNS:*.wing.alibaba-inc.com,
DNS:*.workbench.alibaba-inc.com,
DNS:*.wscrosstool-bops.alibaba.com,
DNS:*.x-medic.alibaba-inc.com,
DNS:*.xnet2-model.alibaba-inc.com,
DNS:*.xnet2-service.alibaba-inc.com,
DNS:*.xunxi.alibaba.com,
DNS:*.yamp.alibaba-inc.com,
DNS:*.youku.alibaba.com,
DNS:*.yp.alibaba.com,
DNS:*.yuekeyun.cn,
DNS:*.zaihuadong.alibaba.com,
DNS:*.zebred.com,
DNS:*.zeus.alibaba.com,
DNS:*.zhanzhang.sm.cn,
DNS:*.zzd.alibaba-inc.com,
DNS:*.zzd.sm.cn,
DNS:alibabadesign.com,
DNS:alibabaued.com,
DNS:alidns.com,
DNS:dcdcrm.com,
DNS:ewtp.com,
DNS:goofish.com,
DNS:keruyun.com,
DNS:myquark.cn,
DNS:quark.cn,
DNS:shishike.com,
DNS:sm.cn,
DNS:tiyan.plus,
DNS:uc-engine.cn,
DNS:yisou.com,
DNS:yunshangzhipian.com,
DNS:alibaba.com
```
