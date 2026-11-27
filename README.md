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
    └── 20-types-of-webpage-animations.html              # 20 种网页动效 · 交互式演示文稿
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

### 如何使用

1. 克隆仓库或直接下载：

   ```bash
   git clone https://github.com/xiaolongxia291/ai-knowledge-base.git
   ```

2. 在文件管理器中**双击** `enhance-aesthetic-appreciation/20-types-of-webpage-animations.html`，用任意现代浏览器打开即可放映，无需安装任何依赖或启动服务。
3. 用键盘 `←` / `→` 翻页，页面上的演示可以随意交互。


### 说明

- 所有示例均为纯 HTML / CSS / JavaScript（部分使用 SVG 与 Canvas），无第三方框架依赖，便于理解和移植。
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
    └── 20-types-of-webpage-animations.html              # 20 web motion effects · interactive deck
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

### How to use

1. Clone the repo or download it:

   ```bash
   git clone https://github.com/xiaolongxia291/ai-knowledge-base.git
   ```

2. **Double-click** `enhance-aesthetic-appreciation/20-types-of-webpage-animations.html` to open it in any modern browser. No installation or server required.
3. Use `←` / `→` to page through, and interact with the demos freely.

> Tip: for a local preview server, avoid the ports `3001` / `5173` already in use on some machines — e.g. `python -m http.server 8080`.

### Notes

- All examples are plain HTML / CSS / JavaScript (with some SVG and Canvas), with no third-party framework dependencies, so they are easy to read and port.
- Each effect includes suggestions on where it fits — and where it doesn't. Always weigh accessibility and performance in production.

### Feedback

- Found a bug or have a better implementation? Issues and Pull Requests are welcome.
- If you build something nice with it, I'd love to hear about it.
