# 11. 品牌视觉与 AGW 图标设计规范

![AGW Favicon](assets/favicon.svg)

Ferry / **AGW（Agent Gateway）** 的默认网站图标（`favicon.svg`）以 **「Agent Gateway · Agent Going Well」** 为核心理念，采用纯矢量几何路径绘制，确保在 `16×16` 浏览器标签页、`32×32` 书签栏以及高分屏 PWA 图标下均保持极高辨识度与一致性。

---

## 1. 核心设计寓意

| 视觉元素 | 形态特征 | 寓意解读 |
| :--- | :--- | :--- |
| **深空靛蓝圆角底徽（Squircle）** | `64×64` 画布、`rx=15` 圆角矩形，深蓝渐变底座 + 柔光描边 | 象征稳健、低延迟的网络基础设施底座，同时兼顾浅色与深色浏览器标签页的视觉对比度。 |
| **青紫渐变网关拱门（Gateway Portal）** | 居中对称拱形门洞与底部门槛基线 | 直观呈现 **Gateway（网关）** 门户意象，同时暗合字母 **`A`** 的结构；左右门柱隐喻 **Ingress（入站）** 与 **Egress（出站）** 双域对称边界。 |
| **穿门跃升的翠绿对勾脉冲（Going Well）** | 从左侧青色节点进入、经底部折点跃升至右侧翠绿节点 | 一笔双关：既构成代表 **“一切顺利 / 健康通过（Going Well）”** 的对勾（Checkmark），也勾勒出流量从 **Ingress → Gateway → Egress** 顺畅无阻、经安全校验后安全放行的动态轨迹。 |
| **右上角翠绿四芒星（Agent Spark）** | 跃升轨迹延伸方向顶端的四芒星芒 | 点题 **AI Agent（智能体）** 与智能路由属性，象征智能体请求在网关护航下稳定、高效、合规地运行。 |

---

## 2. 标准配色方案（Color Tokens）

| 用途 | 色值（Hex） | 说明 |
| :--- | :---: | :--- |
| **深色底徽渐变** | `#0B1224` → `#111F3E` → `#0D2942` | 科技深蓝底色，与内嵌 Dashboard 暗色主题无缝衔接 |
| **网关拱门渐变（Ingress / Egress）** | `#38BDF8` → `#6366F1` → `#A855F7` | 青蓝（Ingress 主题色）过渡至靛紫（Egress 主题色） |
| **Going Well 轨迹渐变** | `#22D3EE` → `#34D399` → `#4ADE80` | 青色流转至健康翠绿，强化“正常/通过/顺畅”语义 |
| **AI Agent 星芒** | `#34D399` | 视觉焦点，与成功态出站节点呼应 |

---

## 3. 工程规格与引用方式

- **零字体依赖**：全部由 `<rect>`、`<path>`、`<circle>` 构成，不依赖任何系统字体，跨 Chrome / Safari / Firefox / Edge 像素级一致。
- **内嵌分发**：源文件位于代码仓 `assets/favicon.svg`（文档仓同步保存于 `docs/assets/favicon.svg`），由 `ferry-proxy` 在编译期通过 `include_str!` 直接嵌入单二进制，暴露为 `GET /favicon.svg` 与 `GET /favicon.ico`（附带 `Cache-Control: public, max-age=86400`）。
- **HTML 标准引用**：
  ```html
  <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
  ```
