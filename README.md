# AI 知识库 · AI Knowledge Base

> 分享 AI 知识的开源工程。
> Share AI knowledge with everyone.

---

## 中文

### 这是什么

这个仓库收录我在学习 AI 内容时整理的资料、演示与工具，希望把「看得懂、用得上」的东西沉淀下来，让每一个想学 AI、想用 AI 做东西的人都能少走弯路。内容会持续更新。

### 目录结构

```text
3ai-knowledge-base/
└── enhance-aesthetic-appreciation/   # 提升 vibe coding 审美的内容
    ├── 18-Interactive-Web-Animations.html               # 18 个网页动效 · Three.js / p5.js / D3.js 演示文稿
    ├── 20-types-of-webpage-animations.html              # 20 种网页动效 · 交互式演示文稿
    └── color_atlas_12_palettes_portrait.html            # 12 组网页配色 · Color Atlas 竖屏演示文稿
```

### enhance-aesthetic-appreciation —— 提升 vibe coding 审美

用 AI（vibe coding）快速把想法做成产品时，功能往往不是短板，**审美**才是。这个目录专门收集能直接提升作品质感的内容：可运行、可临摹、可复制源码的动效与设计参考。

#### 20种平面动效 · Motion Field Guide

一个**单文件、零依赖**的交互式演示文稿，双击用浏览器打开即可放映。每一页都包含三部分：

- **可交互演示（Live Demo）**：鼠标悬停、点击、滚动即可体验真实效果
- **实现要点**：适用场景、参数建议与常见坑（如 `transform` + `opacity` 优于动画布局属性、`prefers-reduced-motion` 等）
- **核心源码**：可直接复制到项目里的精简代码

页面按 **16:9 横屏** 设计，用键盘 `←` / `→` 翻页。

**包含的 20 种动效：**

| # | 动效 | # | 动效 |
|---|------|---|------|
| 1 | 磁吸按钮 · Magnetic CTA | 11 | 按钮水波纹 · Ripple Feedback |
| 2 | 文字错落揭示 · Stagger Reveal | 12 | 3D 翻转卡片 · Flip Card |
| 3 | 流动极光背景 · Aurora | 13 | 拖拽横向画廊 · Drag Carousel |
| 4 | 3D 倾斜卡片 · Tilt Card | 14 | 数字递增 · Count Up |
| 5 | 无缝循环跑马灯 · Marquee | 15 | 柔和弹窗 · Modal Transition |
| 6 | 横向进度条 · Scroll Reveal | 16 | 轻提示 · Toast Notification |
| 7 | 多层视差场景 · Parallax | 17 | 骨架屏闪光 · Skeleton Shimmer |
| 8 | SVG 路径描边 · Line Draw | 18 | 平滑手风琴 · Accordion |
| 9 | 粒子连线背景 · Particle Network | 19 | 轨道加载器 · Orbit Loader |
| 10 | 鼠标聚光 · Cursor Spotlight | 20 | 阅读进度条 · Scroll Progress |

这 20 个动效被归为 5 类：**CSS 动画**、**SVG / Canvas**、**指针交互**、**滚动驱动**、**状态交互**。

#### 18个可交互网页动效精选 · Interactive Web Animations

同样是一个**单文件**的交互式演示文稿，基于 **Three.js / p5.js / D3.js** 三大库，每页一个可交互效果，左侧实时预览、右侧说明与源码：

- **实时预览（Live Preview）**：内嵌沙箱页面，鼠标移动 / 点击 / 拖拽即可体验，可点「重播动效」重新触发入场
- **实现机制与调参方向**：说明用到的 API 与可以调整的参数
- **核心源码**：可直接复制使用的精简代码

页面按 **16:9 横屏** 设计，支持键盘 `←` / `→`（以及 `PageUp` / `PageDown` / 空格）翻页，移动端可左右滑动切换。

**包含的 18 个动效（6 / 6 / 6 分布）：**

| # | Three.js · 空间动效 | # | p5.js · 生成艺术 | # | D3.js · 数据可视化 |
|---|---------------------|---|------------------|---|--------------------|
| 1 | 星尘粒子 · 3D Hero | 7 | 流场线条 · Generative Flow | 13 | 交错柱状图 · Staggered Bars |
| 2 | 动态波面 · Kinetic Wave | 8 | 星群网络 · Constellation | 14 | 力导向网络 · Force Graph |
| 3 | 轨道装置 · Orbital Object | 9 | 地形等高线 · Topographic Waves | 15 | 路径绘制 · Animated Line Chart |
| 4 | 点击爆散 · Particle Burst | 10 | 水波涟漪 · Click Ripples | 16 | 环形指标 · Radial Gauge |
| 5 | 悬浮卡片 · 3D Tilt | 11 | 萤火粒子 · Firefly Field | 17 | 气泡聚合 · Bubble Pack |
| 6 | 无限光环隧道 · Ring Tunnel | 12 | 径向波形 · Radial Pulse | 18 | 旭日层级 · Interactive Sunburst |

> 说明：该演示的预览页面通过 CDN 加载 Three.js / p5.js / D3.js，首次打开某页需要联网；主演示文稿本身仍是单文件，无需构建。

#### 12组网页配色 · Color Atlas

一个**单文件**的竖屏（**3:4**）交互式配色参考手册，聚焦「提升 vibe coding 审美」中的**色彩**一环。每页是一个完整的配色方案，含：

- **示例配色板**：5 色组合，标注色彩名称与 HEX 色值（示例色板，非案例官方取色）
- **视觉参考案例**：真实网页/设计作品截图与来源链接，方便对照临摹
- **推荐场景与配色比例**：适合的行业/产品类型，以及主色、辅色、强调色的用量比例与使用建议

页面按 **3:4 竖屏**设计，支持键盘 `←` / `→`（以及 `PageUp` / `PageDown` / 空格）翻页，移动端可左右滑动切换；并适配 `prefers-reduced-motion`。

**包含的 12 组配色（每页一个色系）：**

| # | 配色 | 色系 | # | 配色 | 色系 |
|---|------|------|---|------|------|
| 1 | 暖调中性 | 极简与中性 | 7 | 胶片年代 | 复古与怀旧 |
| 2 | 午夜量子 | 科技与未来感 | 8 | 包豪斯原色 | 编辑与艺术 |
| 3 | 森林苔原 | 自然与大地 | 9 | 深海商务 | 商务与专业 |
| 4 | 晨雾马卡龙 | 清新与轻盈 | 10 | 紫夜沉浸 | 暗黑与沉浸式 |
| 5 | 黑金典藏 | 高级与奢华 | 11 | 青金东方 | 东方与文化 |
| 6 | 多巴胺爆发 | 活力与高饱和 | 12 | 极光渐变 | 渐变与色彩实验 |

> 说明：每页的「视觉参考」图片链接自外部图源，需联网加载；图片失效时会自动降级为文字说明，并可点击来源链接查看原作品。

### 如何使用

1. 克隆仓库或直接下载：

   ```bash
   git clone https://github.com/xiaolongxia291/ai-knowledge-base.git
   ```

2. 在文件管理器中**双击**对应 HTML 文件，用任意现代浏览器打开即可放映，无需安装任何依赖或启动服务：
   - `enhance-aesthetic-appreciation/20-types-of-webpage-animations.html`
   - `enhance-aesthetic-appreciation/18-Interactive-Web-Animations.html`
   - `enhance-aesthetic-appreciation/color_atlas_12_palettes_portrait.html`
3. 用键盘 `←` / `→` 翻页，页面上的演示可以随意交互。


### 说明

- 所有示例均为纯 HTML / CSS / JavaScript 实现（部分使用 SVG 与 Canvas）；`18-Interactive-Web-Animations.html` 的预览通过 CDN 引入 Three.js / p5.js / D3.js，无需构建，但首次加载需要联网；`color_atlas_12_palettes_portrait.html` 的视觉参考图片链接自外部图源，同样需要联网。
- 文中对动效「适合 / 不适合」用在哪里给出了建议，实际项目请结合无障碍（可访问性）与性能一并考虑。

### 交流与反馈

- 发现错误、有更好的实现方式，欢迎提 Issue 或 Pull Request。
- 如果你用它做出了好看的作品，也欢迎来和我分享。

---

## English

### What is this

A collection of notes, demos, and tools I put together while learning AI knowledge. The goal is simple: capture what is **easy to understand and actually usable**, so anyone who wants to learn AI — or build things with AI — can save time. The repository is updated continuously.

### Repository structure

```text
3ai-knowledge-base/
└── enhance-aesthetic-appreciation/   # Content that levels up your vibe-coding taste
    ├── 18-Interactive-Web-Animations.html               # 18 web animations · Three.js / p5.js / D3.js deck
    ├── 20-types-of-webpage-animations.html              # 20 web motion effects · interactive deck
    └── color_atlas_12_palettes_portrait.html            # 12 web color palettes · Color Atlas portrait deck
```

### enhance-aesthetic-appreciation — level up your vibe-coding taste

When you use AI (vibe coding) to turn ideas into products fast, features are rarely the bottleneck — **taste** is. This folder collects content that directly raises the quality of what you build: runnable, copyable motion and design references.

#### 20 Web Motion Effects · Motion Field Guide

A **single-file, zero-dependency** interactive deck — just double-click and open it in any browser. Every slide has three parts:

- **Live Demo** — hover, click, and scroll to feel the real effect
- **Implementation notes** — where to use it, suggested parameters, and common pitfalls (e.g. animating `transform` + `opacity` instead of layout properties, respecting `prefers-reduced-motion`)
- **Core source code** — trimmed, ready-to-paste code for your own project

Designed for a **16:9 landscape** screen; use `←` / `→` to page through.

**The 20 effects:**

| # | Effect | # | Effect |
|---|--------|---|--------|
| 1 | Magnetic CTA | 11 | Ripple Feedback |
| 2 | Stagger Reveal | 12 | Flip Card |
| 3 | Aurora Background | 13 | Drag Carousel |
| 4 | Tilt Card | 14 | Count Up |
| 5 | Marquee | 15 | Modal Transition |
| 6 | Scroll Reveal | 16 | Toast Notification |
| 7 | Parallax | 17 | Skeleton Shimmer |
| 8 | SVG Line Draw | 18 | Accordion |
| 9 | Particle Network | 19 | Orbit Loader |
| 10 | Cursor Spotlight | 20 | Scroll Progress |

They are grouped into 5 categories: **CSS Animation**, **SVG / Canvas**, **Pointer Interaction**, **Scroll-driven**, and **State Interaction**.

#### 18 Interactive Web Animations · Three.js / p5.js / D3.js

A single-file interactive deck built on **Three.js, p5.js and D3.js** — one live effect per slide, with a sandboxed preview on the left and notes plus source code on the right:

- **Live preview** — a sandboxed page inside the deck; hover, click or drag to feel the effect, or hit “Replay” to re-trigger the entrance
- **Mechanism & tuning** — the APIs involved and the parameters worth tweaking
- **Core source code** — trimmed, ready-to-paste code

Designed for a **16:9 landscape** screen; page with `←` / `→` (also `PageUp` / `PageDown` / `Space`), or swipe left/right on mobile.

**The 18 effects (6 / 6 / 6):**

| # | Three.js · Spatial | # | p5.js · Generative | # | D3.js · Data Viz |
|---|--------------------|---|--------------------|---|------------------|
| 1 | 3D Starfield Hero | 7 | Generative Flow Field | 13 | Staggered Bars |
| 2 | Kinetic Wave Mesh | 8 | Interactive Constellation | 14 | Force Graph |
| 3 | Orbital Object | 9 | Topographic Waves | 15 | Animated Line Chart |
| 4 | Particle Burst | 10 | Click Ripples | 16 | Radial Gauge |
| 5 | 3D Tilt Card | 11 | Firefly Field | 17 | Bubble Pack |
| 6 | Ring Tunnel | 12 | Radial Pulse | 18 | Interactive Sunburst |

> Note: the preview iframes load Three.js / p5.js / D3.js from a CDN, so the first open of each slide needs a network connection. The deck itself is still a single file with no build step.

#### 12 Web Color Palettes · Color Atlas

A **single-file**, portrait-orientation (**3:4**) interactive color reference, focused on the **color** side of leveling up your vibe-coding taste. Each slide is a complete palette and includes:

- **Sample palette** — a 5-color combination with names and HEX values (a sample palette, not the official colors of the referenced site)
- **Visual reference** — a real website/design screenshot with a link to the source, handy for study and imitation
- **Recommended use & color ratio** — suitable industries/product types, plus how much to use the base, secondary and accent colors and how

Designed for a **3:4 portrait** screen; page with `←` / `→` (also `PageUp` / `PageDown` / `Space`), or swipe left/right on mobile. Respects `prefers-reduced-motion`.

**The 12 palettes (one color family per slide):**

| # | Palette | Family | # | Palette | Family |
|---|---------|--------|---|---------|--------|
| 1 | Warm Neutral | Minimal & neutral | 7 | Film Era | Retro & nostalgic |
| 2 | Midnight Quantum | Tech & future | 8 | Bauhaus Primaries | Editorial & artistic |
| 3 | Forest Tundra | Nature & earth | 9 | Deep Sea Business | Business & pro |
| 4 | Morning Macaron | Fresh & light | 10 | Violet Night | Dark & immersive |
| 5 | Black & Gold | Premium & luxury | 11 | Teal-Gold Orient | Eastern & cultural |
| 6 | Dopamine Burst | Vibrant & high-sat | 12 | Aurora Gradient | Gradient & color play |

> Note: the “visual reference” images on each slide are linked from external sources and need a network connection. If an image fails to load, it degrades to a text note with a link to the original work.

### How to use

1. Clone the repo or download it:

   ```bash
   git clone https://github.com/xiaolongxia291/ai-knowledge-base.git
   ```

2. **Double-click** one of the HTML files to open it in any modern browser. No installation or server required:
   - `enhance-aesthetic-appreciation/20-types-of-webpage-animations.html`
   - `enhance-aesthetic-appreciation/18-Interactive-Web-Animations.html`
   - `enhance-aesthetic-appreciation/color_atlas_12_palettes_portrait.html`
3. Use `←` / `→` to page through, and interact with the demos freely.

> Tip: for a local preview server, avoid the ports `3001` / `5173` already in use on some machines — e.g. `python -m http.server 8080`.

### Notes

- All examples are plain HTML / CSS / JavaScript (with some SVG and Canvas). The previews in `18-Interactive-Web-Animations.html` pull Three.js / p5.js / D3.js from a CDN — no build step, but the first load needs a network connection. The visual-reference images in `color_atlas_12_palettes_portrait.html` are linked from external sources and likewise need a network connection.
- Each effect includes suggestions on where it fits — and where it doesn't. Always weigh accessibility and performance in production.

### Feedback

- Found a bug or have a better implementation? Issues and Pull Requests are welcome.
- If you build something nice with it, I'd love to hear about it.
