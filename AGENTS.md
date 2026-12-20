# AGENTS.md — Zachary's Mindscape

本文件为 AI Agent 与协作者提供项目结构、**设计语言规范**、前端架构约束与工程工作流说明。修改前端样式、交互或脚本前请先阅读本规范，确保改动始终符合站点气质。

---

## 1. 项目概览

- **站点**：Zachary's Mindscape（*Comprehension is compression.*）— https://www.zigao.ac
- **技术栈**：Astro 7（静态输出 `output: 'static'`）、纯 CSS（无 Tailwind/UI 框架）、KaTeX 本地数学渲染、Shiki 代码高亮、Astro `<ClientRouter />`（View Transitions API + Hover Prefetch）。
- **目录结构**：
  - `astro/`：博客源码与构建工程（所有前端开发在此目录进行）。
    - `src/styles/global.css`：全站设计令牌与组件样式。
    - `src/styles/math.css`：KaTeX 功能性布局规则（**修改视觉主题时必须原样保留**）。
    - `src/layouts/BaseLayout.astro`：全局壳层、`ClientRouter` 与顶部导航进度条。
    - `src/components/`：`Header`、`Footer`、`CategoryNav`、`PostCard`、`Search`、`Icon`。
    - `src/pages/`：首页、分类页、归档页、标签页、文章详情页、RSS、搜索索引、404。
    - `scripts/`：Shiki 代码块转换（`shiki-code-blocks.mjs`）、语法配色（`code-theme.mjs`）、洛谷公式兼容与同步脚本。
  - `luogu-archive/`：洛谷历史文章只读原始归档（**禁止修改原文件**）。

---

## 2. 设计语言（Design Language）

整体气质关键词：**简约大气、高级克制、硬朗建筑感（Swiss Print / Editorial Monograph）**。

### 2.1 核心几何原则：严格零圆角（`border-radius: 0`）
- 全站所有容器、按钮、卡片、输入框、标签、弹窗、徽标、焦点框**统一采用零圆角（`border-radius: 0`）**，避免泛化的圆角 SaaS 卡片、气泡胶囊（pill）或大面积模糊阴影。
- 视觉层次与设计感通过以下手段建立，而非圆角与厚重阴影：
  1. **边框层级对比**：极细浅灰线（`--line`）→ 利落边框线（`--line-strong`）→ 深墨色焦点/压重线（`--ink`）。
  2. **克制的实色错位投影**：如置顶卡片 `4px 4px 0 var(--wash)`、搜索弹窗 `8px 8px 0 rgba(23, 28, 34, 0.08)`、按钮微偏移 `2px 2px 0`。
  3. **极简几何标识**：用 `2px` 竖线、`4×4px` 小方块替代圆点；用反色填充（白底黑框 ↔ 深墨底白字）替代彩色渐变。

### 2.2 色彩系统（纯白纸面 · 冷灰蓝与深墨）
保持 `color-scheme: light` 与纯白底色，不随意引入暖黄底色或高饱和点缀色：

| Token | 色值 | 用途 |
|---|---|---|
| `--paper` | `#ffffff` | 主画布纯白背景 |
| `--paper-subtle` | `#f8fafc` | 置顶卡片、表头、引用块、悬停底色 |
| `--ink` | `#171c22` | 主标题、深色代码块标签、压重线、焦点框 |
| `--ink-body` | `#323b45` | 长文正文墨色（保证长阅读舒适度） |
| `--muted` | `#64717e` | 摘要、次级导航、引用文字 |
| `--subtle` | `#8b97a4` | 日期、计数、快捷键提示、分隔符 |
| `--line` | `#e7ecf1` | 常规分割线、表格行线 |
| `--line-strong` | `#d3dce6` | 交互控件与代码块外框线 |
| `--wash` | `#f2f5f8` | 行内代码底色、错位投影、轻交互底色 |
| `--accent` | `#315374` | 普鲁士板岩蓝强调色（链接、分类、TOC 激活轨道） |
| `--accent-soft` | `#eef3f8` | 强调浅底、悬停错位投影 |
| `--accent-line` | `rgba(49, 83, 116, 0.26)` | 强调细边框、下划线 |

### 2.3 字体与阅读韵律
- **字体栈**：衬线标题（`Georgia, 'Songti SC', 'STSong', 'Source Han Serif SC', 'Noto Serif CJK SC', serif`）+ 系统无衬线正文（`-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'PingFang SC', ...`）+ 本地 `JetBrains Mono` 等宽字体。
- **阅读栏宽**：`--reading-width: 740px`，兼顾中文排版密度与长公式/代码展示。
- **排印细节**：开启 `font-feature-settings: 'kern' 1, 'liga' 1` 与 `text-rendering: optimizeLegibility`；日期、计数、表格统一使用 `font-variant-numeric: tabular-nums`；正文标题保留克制的淡板岩蓝底饰下划线。

### 2.4 关键组件规范
- **页眉与分类导航**：页眉稳固留白；桌面端搜索入口为带 `⌘K` / `Ctrl K` 键帽的锐利线框按钮；首页与分类页共享底线式分类导航栏（`全部 / 题解 / 笔记 / 游记` + 计数）。
- **置顶文章卡片（`.post-card.is-pinned`）**：浅灰纸面 + `1px` 细框 + `2px` 深墨顶边 + `4px` 实色错位浅投影；`置顶` 徽标为直角细框 + `4×4px` 强调色方块。
- **代码块（`.code-block`）**：硬朗直角结构——左上角齐平贴边深墨色语言标签（`--ink` 底白字，无语言/纯文本统一显示为 `text`）紧接齐平细框复制按钮，悬停收紧为深墨框，复制成功反馈为墨绿框与勾选图标；代码区采用 `scripts/code-theme.mjs` 雾蓝石墨浅色高亮。
- **表格（`.prose table`）**：无左右侧边的开放式三线表——顶底 `1px solid #9aa8b6`、表头底线 `1px solid #b8c4d0` + `--paper-subtle` 底色、行间 `1px solid var(--line)`，兼顾线条硬朗与呼吸感，避免粗黑压顶。
- **引用与标签**：引用块为直角 `2px` 强调色左线 + 浅灰底；文末标签为直角细框，悬停整块反转为深墨底白字。
- **文章目录（TOC）与归档**：`>= 1280px` 展示右侧吸顶目录，采用左侧竖线轨道单点追踪当前章节；时间归档左侧年份吸顶，行悬停浮现左侧 `2px` 内嵌色条与右上箭头。
- **搜索弹窗（`<dialog>`）**：毛玻璃遮罩 + `1px` 深墨色直角外框 + `8px` 错位灰影，支持 `⌘K`/`Ctrl+K` 唤起、`↑`/`↓` 选择、`Enter` 跳转与 `Esc` 关闭，隐藏 WebKit 原生重复清除按钮。

---

## 3. 无刷新路由与客户端脚本规范

站点使用 Astro 原生 `<ClientRouter />`（View Transitions API）与 `prefetch: { prefetchAll: true, defaultStrategy: 'hover' }` 实现无刷新内容切换：

- **过渡策略**：
  - `Header`（`transition:name="site-header"`）与 `Footer`（`transition:name="site-footer"`）设置 `transition:animate="none"` 保持稳固不闪烁。
  - `<main transition:name="page-content">` 执行克制的淡出（`110ms`）与轻升淡入（`210ms`）。
  - 顶部 `2px` 加载进度条（`nav-progress`）与搜索弹窗（`site-search`）通过 `transition:persist` 跨页持久化，避免重复拉取 `/search.json`。
  - 非 HTML 链接（如 `/rss.xml`）必须添加 `data-astro-reload`。
- **脚本编写铁律**：
  1. 页面级 DOM 初始化必须挂载在 `document.addEventListener('astro:page-load', ...)`。
  2. 绑定到 `window` 的监听（如滚动进度条、TOC 滚动追踪）必须通过 `AbortController` 在 `astro:before-swap` 时清理，严禁泄漏或重复绑定。
  3. 动态注入的 DOM（如代码块复制按钮）必须做幂等判重。
  4. 全局交互（如搜索唤起、移动端菜单开关）优先使用 `document` 事件委托，只注册一次。

---

## 4. 不可破坏的约束

1. **数学排版**：严禁改动 `astro/src/styles/math.css` 中的功能性滚动与右对齐公式编号规则。
2. **可访问性与动效**：所有交互元素保留 `:focus-visible`、语义化 `aria-*` 属性，并在 `@media (prefers-reduced-motion: reduce)` 下关闭过渡与 View Transitions 动画。
3. **Markdown 渲染缓存**：修改 `astro/scripts/shiki-code-blocks.mjs`、`code-theme.mjs` 或 `remark-luogu-math.mjs` 后，需删除 `astro/node_modules/.astro/data-store.json` 再执行构建，否则 Astro 内容缓存不会重新渲染旧文章。
4. **原始归档只读**：不要修改 `luogu-archive/` 下的历史归档文件。

---

## 5. 开发与发布命令

在 `astro/` 目录（Node.js 24 LTS）执行：

```bash
npm run dev      # 启动本地开发服务（默认 127.0.0.1:4321）
npm run check    # Astro + TypeScript 诊断（提交前须 0 error / 0 warning）
npm run build    # 生成静态站点到 dist/（提交前须完整通过）
npm run preview  # 预览 dist/ 构建产物
```

推送到 `main` 分支后，`.github/workflows/deploy.yml` 会自动检查、构建并同步部署到 GitHub Pages 与 Cloudflare Pages（`zigao-blog`）。
