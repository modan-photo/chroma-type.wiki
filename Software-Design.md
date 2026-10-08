# Software Design Document — ChromaType

| 字段 | 内容 |
| --- | --- |
| 版本 | 1.5 |
| 状态 | Draft |
| 日期 | 2026-10-08 |
| 关联需求 | [Product Requirements](Product-Requirements) |
| 关联功能设计 | [Feature Design](Feature-Design) |
| 目标版本 | v0.1 MVP，兼顾后续扩展 |

## 1. 项目说明

### 1.1 项目

**项目名称：** ChromaType  
**软件形态：** 纯前端静态 Web 应用  
**主仓库：** `modan-photo/chroma-type`  
**生产部署：** GitHub Pages  

### 1.2 说明

ChromaType 为设计师、前端开发者和独立创作者提供两个彼此隔离的工具：按来源浏览和导出只读调色板，以及预览内置开放字体或当前会话中的本地字体。应用无需账号和业务后端，核心处理在浏览器内完成。

本文在产品需求和功能设计基础上，定义 MVP 的软件架构、模块边界、数据结构、构建流程、页面导航、浏览器接口、测试边界和部署流程。本文不改变需求范围；未确认的技术细节集中记录在第 9 章。

当前主仓库是 React、TypeScript 与 Vite 初始脚手架，尚未实现本文描述的业务模块。文中“目标设计”表示待实现架构，不表示当前代码已经具备该能力。

### 1.3 修订历史

| 日期 | 版本 | 说明 | 作者 |
| --- | --- | --- | --- |
| 2026-10-07 | 0.1 | 根据 PRD、Feature Design、Wiki 首页和主仓库现状建立初稿 | TBD |
| 2026-10-07 | 0.2 | 明确随应用打包的 typeface 元数据 JSON 结构 | TBD |
| 2026-10-07 | 0.3 | 注明 typeface 元数据字段设计来源于 Google Fonts 元数据模型 | TBD |
| 2026-10-07 | 0.4 | 确认 `colorjs.io@0.7.1` 色彩计算方案并关闭 ISSUE-001 | TBD |
| 2026-10-07 | 0.5 | 确认 Tailwind CSS v4 应用集成与 P1 导出格式并关闭 ISSUE-002 | TBD |
| 2026-10-07 | 0.6 | 将 ISSUE-003 保留为待处理，首发数据集需先进一步完成功能细化 | TBD |
| 2026-10-07 | 0.7 | 固定 IBM Plex 字体版本、来源提交、WOFF2 文件及 SHA-256 并关闭 ISSUE-004 | TBD |
| 2026-10-07 | 0.8 | 确认“中性工作室”视觉设计系统、主题 Token、响应式规则和组件视觉基线并关闭 ISSUE-005 | TBD |
| 2026-10-07 | 0.9 | 确认目标设备、Slow 4G 网络基线、性能预算和 IBM Plex Sans SC 延迟加载规则并关闭 ISSUE-006 | TBD |
| 2026-10-07 | 1.0 | 确认 Playwright、axe-core、Lighthouse CI 和人工无障碍检查组成的浏览器验收方案并关闭 ISSUE-007 | TBD |
| 2026-10-07 | 1.1 | 固定应用、测试及工具链兼容版本和 npm 锁定策略并关闭 ISSUE-008 | TBD |
| 2026-10-08 | 1.2 | 增加由各 typeface 元数据生成的全局字体 `manifest.json`，作为运行时字体目录入口 | TBD |
| 2026-10-08 | 1.3 | 增加字体卡片目录与详情路由、八字重样张、ASCII 示例及字重/字号控制；扩展字体元数据并登记新增文件与性能待办 | TBD |
| 2026-10-08 | 1.4 | 将内置字体调整为不限于 IBM Plex 的可扩展开放字体目录；采用 100～900 常见字重并只展示实际打包档位 | TBD |
| 2026-10-08 | 1.5 | 字体详情与排版控制统一按 100～900 九个预设值渲染，不再限制为当前字体实际文件档位 | TBD |

## 2. 概述

### 2.1 目的

本文面向前端开发、测试、可访问性审查、产品评审和项目维护人员，用于：

- 将需求映射到可实现的软件域、组件和数据流；
- 固化已确认的构建时与运行时边界；
- 约束调色板与字体预览之间的隔离关系；
- 为自动化测试、GitHub Actions 和 GitHub Pages 发布提供实现依据；
- 公开仍需确认的技术决策，避免实现阶段隐式选择。

### 2.2 范围

本文覆盖 MVP：

- 七个 HashRouter 页面及其导航关系；
- 按来源隔离的调色板源数据、构建校验和运行时读取；
- 调色板浏览、详情、色值格式化、复制、对比度与 CSS Variables 导出；
- 内置开放字体卡片目录、字体详情、预设字重样张和当前会话本地字体预览；
- H1～H6、Body、Caption 排版层级及浅色/深色观察模式；
- 完整简体中文 i18n 资源与缺失键诊断；
- 响应式、键盘操作和 WCAG 2.2 Level AA 发布约束；
- 静态构建、测试和 GitHub Pages 部署。

本文保留 P1 设计扩展点，但不把搜索筛选、JSON/Tailwind/图片导出、英文界面或高级色彩工具纳入 MVP 验收。本文不设计账号、后端 API、数据库、云同步、收藏、分析埋点或用户数据持久化。

### 2.3 需求

架构设计由以下约束驱动：

- 应用必须是可由 GitHub Pages 托管的静态单页应用；
- 所有颜色只能来自项目构建产物，运行时不得创建或编辑；
- 不同数据来源必须从源文件到导出结果保持隔离；
- 调色板和字体预览不得共享业务状态；
- 本地字体只能存在于当前浏览器会话；
- 核心能力不得依赖服务端或运行时第三方服务；
- 用户数据不得写入 localStorage、IndexedDB 或应用管理的持久缓存；
- 全部 MVP 界面文案必须通过 `zh-CN` 翻译资源提供；
- 产品自身以 WCAG 2.2 Level AA 为发布基线。

#### 2.3.1 估算

未提供。本文不推测工时；实现估算应在依赖版本、数据源清单、视觉稿和测试范围确认后另行制定。

#### 2.3.2 需求追踪矩阵

| 需求编号 | SDD 设计元素 | 覆盖说明 |
| --- | --- | --- |
| `PR-PAL-001` | 5.2.2 调色板域；6.1 静态数据；7.3.1 浏览数据集 | 数据集隔离、列表和无限滚动 |
| `PR-PAL-002` | 5.2.2.3 复制与导出组件；8.2 Clipboard 接口 | 单色与整组复制及降级 |
| `PR-PAL-003` | 5.2.2 调色板域；7.2 导航流 | 详情路由、来源归属和返回路径 |
| `PR-PAL-004` | 5.2.2.2 色彩计算组件；6.4 数据转换 | HEX、RGB、HSL、OKLCH 格式化 |
| `PR-PAL-005` | 5.2.2.1 调色板仓储与查询；6.2 临时数据 | P1 搜索、筛选、排序和 URL 状态 |
| `PR-TYP-001` | 5.2.3.2 排版预览状态组件；7.3.3 字体详情 | 会话文本和四个预设 |
| `PR-TYP-002` | 4.8～4.10 字体数据结构；5.2.3.1 字体目录与会话字体组件；8.3 文件与字体接口 | 卡片目录、全局清单、内置字体、20 MiB 本地字体和回退 |
| `PR-TYP-003` | 5.2.3.2 排版预览状态组件；4.6 排版层级 | 参数范围、步长和恢复默认值 |
| `PR-TYP-004` | 5.2.3.2 排版预览状态组件；7.3.3 字体详情 | 八个语义层级 |
| `PR-TYP-005` | 5.2.3 字体预览域；6.1.3 字体资源；7.2～7.3 字体详情 | 预设字重样张、自定义文本、字号与字重 |
| `PR-TYP-006` | 5.2.3.2 排版预览状态组件 | 固定浅色/深色观察模式 |
| `PR-A11Y-001` | 5.2.2.2 色彩计算组件；4.5 对比度结果 | 六组颜色对及 AA/AAA 判定 |
| `PR-A11Y-002` | 5.2.2.2 色彩计算组件 | P1 更高对比度提示，不修改颜色 |
| `PR-A11Y-003` | 3.6 横切设计；7.1 UI 总览；测试设计 | 语义 HTML、焦点、状态播报和 200% 缩放 |
| `PR-EXP-001` | 5.2.2.3 复制与导出组件；6.4.4 CSS 生成 | 按原始顺序生成 CSS Variables |
| `PR-EXP-002` | 5.2.2.3 复制与导出组件；6.3 导出数据；6.4.5 Tailwind CSS v4 主题片段生成 | P1 JSON 和 Tailwind v4 片段 |
| `PR-EXP-003` | 5.2.2.3 复制与导出组件；6.3 导出数据 | P1 调色板和字体预览图片 |
| `PR-CLR-001`、`PR-CLR-002`、`PR-CLR-003`、`PR-CLR-004`、`PR-CLR-005` | 9. Outstanding Issues | 已延期，不属于 MVP 实现范围 |
| `PR-I18N-001` | 5.2.1.2 国际化组件；6.1.4 翻译资源 | 内置中文资源、回退和构建校验 |
| `PR-I18N-002` | 5.2.1.2 国际化组件；9. Outstanding Issues | P1 英文资源和语言切换扩展点 |

## 3. 系统架构

### 3.1 架构风格

目标系统采用静态单页应用架构。构建过程负责校验和编译调色板数据、打包字体与翻译资源；浏览器只读取静态产物并执行交互、计算、复制和导出。系统不存在业务服务器、数据库或运行时鉴权边界。

```mermaid
flowchart LR
    subgraph Build[构建与发布边界]
        Sources[固定版本调色板源数据] --> Compiler[校验与编译]
        Schemas[JSON Schema 与业务规则] --> Compiler
        Fonts[开放字体、元数据与许可证] --> FontBuild[校验并生成字体 manifest]
        Schemas --> FontBuild
        FontBuild --> Bundle[Vite 构建]
        I18n[zh-CN 翻译资源] --> Bundle
        Compiler --> Generated[按来源隔离的运行时 JSON]
        Generated --> Bundle
        Bundle --> Dist[静态 dist 产物]
        Dist --> Pages[GitHub Pages]
    end

    subgraph Browser[浏览器运行时边界]
        Shell[应用壳与 HashRouter]
        Palette[调色板域]
        Typography[字体预览域]
        BrowserAPI[Clipboard / File / FontFace / Canvas]
        Shell --> Palette
        Shell --> Typography
        Palette --> BrowserAPI
        Typography --> BrowserAPI
    end

    Pages --> Shell
```

### 3.2 当前仓库事实与目标技术栈

| 层级 | 当前仓库事实 | 目标设计 |
| --- | --- | --- |
| UI 框架 | React `19.2.8`、React DOM `19.2.8` 已安装 | 保持 React 函数组件与 TypeScript |
| 语言 | TypeScript `~6.0.2` 已安装 | 业务模型、组件契约和构建脚本使用严格类型 |
| 构建 | Vite `8.3.0` 已安装 | 应用构建前先执行调色板和 i18n 校验 |
| 路由 | 未安装 | 使用 `react-router-dom@7.18.4` 的 `HashRouter` |
| 样式 | 当前为模板 CSS | 精确锁定 `tailwindcss@4.3.3` 与 `@tailwindcss/vite@4.3.3`，采用 Tailwind CSS v4 CSS-first 配置与 CSS Variables |
| 状态 | 仅模板组件本地状态 | React 组件/Context 会话状态与 URL 查询参数；MVP 不引入持久状态层 |
| 色彩计算 | 未安装 | 精确锁定 `colorjs.io@0.7.1`，使用 `colorjs.io/fn` 并通过自有适配器调用 |
| 国际化 | 未安装 | `i18next@26.4.2` + `react-i18next@17.0.16`，资源随构建打包 |
| 测试 | 未安装 | Vitest + Testing Library；Playwright Test 执行浏览器回归，axe-core 执行自动无障碍扫描，Lighthouse CI 执行性能门禁 |
| 部署 | 未配置 | GitHub Actions 构建并发布 `dist` 到 GitHub Pages |

目标依赖全部使用第 3.2.1 节的精确版本并提交 `package-lock.json`。业务代码不得直接依赖色彩库的具体返回结构，应通过色彩适配器隔离后续替换成本。

#### 3.2.1 运行环境与依赖兼容基线

运行环境固定为 Node.js `24.12.0` 和 npm `11.6.2`。`package.json` 必须声明 `engines.node` 为 `24.12.x`、`packageManager` 为 `npm@11.6.2`；开发和 CI 不得使用忽略 engine 错误的参数绕过基线。

| 分类 | 包 | 固定版本 | 兼容性依据 |
| --- | --- | ---: | --- |
| 应用基础 | `react` | `19.2.8` | 当前仓库版本 |
| 应用基础 | `react-dom` | `19.2.8` | 与 React 同版本 |
| 编译 | `typescript` | `6.0.2` | 当前仓库版本 |
| 构建 | `vite` | `8.3.0` | 当前仓库版本 |
| 构建 | `@vitejs/plugin-react` | `6.1.1` | 当前仓库版本 |
| 路由 | `react-router-dom` | `7.18.4` | React ≥18、Node ≥20 |
| 国际化 | `i18next` | `26.4.2` | TypeScript 5、6、7 |
| 国际化 | `react-i18next` | `17.0.16` | React ≥16.8、i18next ≥26.2 |
| 样式 | `tailwindcss` | `4.3.3` | DD-010 |
| 样式 | `@tailwindcss/vite` | `4.3.3` | DD-010 |
| 色彩 | `colorjs.io` | `0.7.1` | DD-009 |
| 单元测试 | `vitest` | `5.0.3` | Vite 6.4/7/8、Node 22.12/24/26+ |
| DOM 测试环境 | `jsdom` | `29.1.1` | Node 20.19、22.13 或 24+ |
| 组件测试 | `@testing-library/dom` | `10.4.2` | `@testing-library/react` 与 jest-dom 的共同 peer 范围 |
| 组件测试 | `@testing-library/react` | `16.3.3` | React 18/19 |
| 组件测试 | `@testing-library/jest-dom` | `7.0.1` | Vitest ≥0.32、Testing Library DOM 10.x |
| 组件测试 | `@testing-library/user-event` | `14.6.7` | Testing Library DOM ≥7.21.4 |
| 浏览器测试 | `@playwright/test` | `1.63.0` | Node ≥20；浏览器二进制随包固定 |
| 无障碍测试 | `@axe-core/playwright` | `4.13.0` | axe-core 4.13 系列、Playwright Core ≥1 |
| 性能测试 | `@lhci/cli` | `0.15.1` | 内置 Lighthouse `12.6.1` |

`jsdom` 不使用当时最新的 `30.1.2`：该版本在 Node 24 分支要求 Node ≥24.15.0，与本项目固定的 Node 24.12.0 不兼容。MVP 不引入 `i18next-browser-languagedetector`、远程翻译后端、全局状态管理库或独立 Playwright 浏览器版本依赖。

### 3.3 设计决策

> **DD-001 — 静态优先，无业务后端。**  
> 核心功能在构建时或浏览器内完成，满足无需账号、低运维和 GitHub Pages 部署约束。其结果是运行时不能依赖服务器保存用户数据或修复无效源数据。

> **DD-002 — 使用 HashRouter。**  
> 路由状态存放在 URL hash 中，避免 GitHub Pages 对深层路径的服务器回退要求。Vite `base` 按仓库子路径配置为 `/chroma-type/`；若未来启用自定义域名，需同步复核该值。

> **DD-003 — 调色板只由构建过程生成。**  
> 源数据通过 Schema 和业务规则校验后生成只读 JSON。错误阻止构建，警告写入报告；运行时不提供颜色编辑或跨来源重组。

> **DD-004 — 调色板域与字体域隔离。**  
> 两个域只共享应用壳、无障碍基础组件和通用工具，不共享颜色、字体或排版业务状态，也不提供联合导出。

> **DD-005 — MVP 不持久化用户状态。**  
> 页面状态保存在内存或明确允许的 URL 查询参数中；不使用 localStorage、IndexedDB、Cookie 或应用管理的持久缓存保存用户内容。

> **DD-006 — MVP 只打包简体中文。**  
> `zh-CN` 同时是默认和回退语言，按 `common`、`palettes`、`typography`、`about` 命名空间拆分；不启用语言检测、远程资源加载或 `saveMissing`。

> **DD-007 — 状态采用局部所有权。**  
> 页面或功能组件拥有自身会话状态；需要刷新或分享恢复的调色板查询条件写入 URL。MVP 不引入跨域全局业务 Store。

> **DD-008 — 打包字体按 typeface 保存结构化元数据。**  
> 每个随应用发布的 typeface 使用一个 `metadata.json` 记录名称、设计者、许可证、分类、加入日期、字体文件、字符子集和固定来源提交，并以可选的 `family`、`type` 支撑卡片页脚。核心字段设计来源于 Google Fonts 字体目录使用的 `METADATA.pb` 元数据模型；`family` 与 `type` 是 ChromaType 已确认的展示扩展。项目将采用的 Protocol Buffer 表达转换为标准 JSON，`fonts` 与 `subsets` 分别使用 JSON 数组。构建在全部单项元数据、许可证、文件和校验和通过后，生成 `public/generated/fonts/manifest.json`，作为运行时发现所有内置 typeface 的唯一集合入口；该清单不得人工维护。

> **DD-009 — 使用 Color.js 作为色彩计算实现。**
>
> 精确锁定 `colorjs.io@0.7.1`，不使用 `^` 或 `~` 版本范围；构建脚本和浏览器运行时均使用可 tree-shaking 的 `colorjs.io/fn` 函数式入口。项目通过 `src/shared/color/adapter.ts` 隔离第三方类型和 API，业务层自行执行已确认的精度与字符串格式化规则。

> **DD-010 — 使用 Tailwind CSS v4 的 CSS-first 集成与导出格式。**
>
> 应用精确锁定 `tailwindcss@4.3.3` 与 `@tailwindcss/vite@4.3.3`，通过 Vite 插件接入，并在样式入口使用 `@import "tailwindcss";`。P1 Tailwind 导出只面向 Tailwind CSS v4，生成顶层 `@theme` 颜色变量，不生成 v3 JavaScript 配置，也不清空默认颜色主题。

> **DD-011 — MVP 使用可扩展的内置开放字体目录。**
>
> IBM Plex Sans SC 是默认字体和已验证基线，但目录可包含其他开放授权字体。每个 typeface 至少包含一个 normal 静态 WOFF2，并在元数据中记录实际文件字重，不要求各字体具有相同档位。预览界面统一以 Thin 100、Extra Light 200、Light 300、Regular 400、Medium 500、Semi Bold 600、Bold 700、Extra Bold 800、Black 900 九个 CSS 预设值渲染；浏览器可按照字体匹配规则使用最接近的已加载字形或合成粗细，界面不得将预设值误述为字体原生档位。每个目录保存既定结构的 `metadata.json`、对应开放许可证原文及独立的 `checksums.sha256`；构建必须核对固定来源提交、文件白名单和 SHA-256。完整首发目录在 `FONT-ISSUE-001` 关闭前不得进入发布候选。

> **DD-012 — 以 Slow 4G 中端移动设备模拟作为性能发布基线。**
>
> 生产构建在 360 × 800 CSS px、DPR 2、150ms RTT、1.6Mbps 下载、750Kbps 上传和 4 倍 CPU 降速条件下执行冷缓存测量。MVP 不引入真实用户监控 SDK；发布判断使用可重复的实验室测试，未来具备足够公开字段数据时再补充第 75 百分位评估。

> **DD-013 — 浏览器验收采用 Playwright、axe-core 与 Lighthouse CI 分层执行。**
>
> Playwright Test 负责跨浏览器功能、键盘与响应式回归，`@axe-core/playwright` 负责可自动检测的 WCAG 2.2 A/AA 规则，Lighthouse CI 负责第 9.1 节的加载指标和资源预算。自动扫描不能替代真实缩放、键盘、屏幕阅读器和人工判断，因此候选版本保留人工发布检查。

> **DD-014 — 直接依赖使用精确版本并以 npm lockfile 复现。**
>
> `package.json` 中的直接依赖不得使用 `^`、`~`、`latest` 或其他浮动范围；安装使用 `--save-exact`，提交 npm 生成的 `package-lock.json`，CI 只执行 `npm ci`。依赖升级必须单独提交，并重新执行构建、单元/组件测试、Playwright、axe 和 Lighthouse CI。Playwright 浏览器版本由 `@playwright/test` 固定，不以 CI 主机的系统浏览器替代。

### 3.4 目标目录结构

```text
chroma-type/
├─ .github/workflows/
│  └─ deploy.yml
├─ data/palettes/<datasetId>/
│  ├─ manifest.json
│  ├─ palettes.json
│  └─ LICENSE*
├─ schemas/
├─ scripts/
│  ├─ palettes/
│  └─ i18n/
├─ tests/
│  ├─ e2e/
│  ├─ accessibility/
│  ├─ performance/
│  └─ fixtures/
├─ public/
│  ├─ fonts/<typeface>/
│  │  ├─ metadata.json
│  │  ├─ checksums.sha256
│  │  ├─ LICENSE.txt
│  │  └─ <font files>
│  └─ generated/
│     ├─ palettes/
│     └─ fonts/
│        └─ manifest.json
├─ src/
│  ├─ app/
│  │  ├─ App.tsx
│  │  └─ routes.tsx
│  ├─ features/
│  │  ├─ palettes/
│  │  └─ typography/
│  ├─ shared/
│  │  ├─ accessibility/
│  │  ├─ color/
│  │  ├─ export/
│  │  └─ ui/
│  ├─ i18n/
│  │  ├─ index.ts
│  │  └─ locales/zh-CN/
│  │     ├─ common.json
│  │     ├─ palettes.json
│  │     ├─ typography.json
│  │     └─ about.json
│  └─ main.tsx
├─ playwright.config.ts
├─ lighthouserc.cjs
├─ budgets.json
└─ vite.config.ts
```

目录表达模块边界，不要求每个目录在首次提交中一次性创建。P1/P2 功能不得提前成为 MVP 可点击入口。

### 3.5 状态与控制流

| 状态 | 所有者 | 生命周期 | 可进入 URL | 持久化 |
| --- | --- | --- | --- | --- |
| 当前路由 | Router | 当前标签页 | 是，hash 路由 | 浏览器历史记录 |
| 活动数据集 | 调色板路由 | 当前调色板流程 | 是，路径参数 | 否 |
| 活动调色板 | 调色板详情路由 | 当前详情 | 是，路径参数 | 否 |
| 搜索/筛选/排序 | 调色板列表 | 当前列表 | P1：是，查询参数 | 否 |
| 已加载批次和滚动位置 | 调色板列表 | 返回列表前 | 否 | 否 |
| 显示色值格式 | 调色板详情 | 当前详情 | 否 | 否 |
| 预览文本与层级参数 | 字体预览 | 当前页面会话 | 否 | 否 |
| 会话字体 | 字体预览 | 当前浏览器文档 | 否 | 否 |
| 观察模式 | 字体预览 | 当前页面会话 | 否 | 否 |

### 3.6 横切设计

**可访问性：** 原生语义元素优先；自定义交互必须提供键盘等价操作、可见焦点和可感知状态。复制、加载、错误和无限滚动状态通过适当的 live region 通知辅助技术，但避免重复播报。

**错误边界：** 路由级异常与数据加载异常不得导致整个应用空白。构建时数据错误应在发布前阻断；运行时无效 URL、静态资源加载失败和浏览器能力拒绝应显示局部恢复路径。

**隐私：** 不接入分析 SDK，不生成用户或设备标识，不上传预览文本、字体文件或后续图片文件。第三方数据和字体的许可证、来源与归属信息随产物展示。

**可测试性：** 颜色转换、格式化、对比度、筛选分类、导出序列化和 Schema 校验实现为无 UI 依赖的纯函数；浏览器 API 通过小型适配器封装，以便测试失败与降级路径。

## 4. 数据字典

### 4.1 `DatasetManifest`

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `schemaVersion` | string | 数据结构版本；必填 |
| `id` | string | 数据集稳定唯一标识；用于目录、路由和导出 |
| `name` | string | 展示名称 |
| `provider` | string | 来源方 |
| `sourceVersion` | string | 固定的上游版本或快照标识 |
| `sourceUrl` | string | 原始来源链接 |
| `license` | string | 许可证名称或标识 |
| `attribution` | string | 产品内展示的归属说明 |
| `paletteIndex` | string[] | 本数据集中调色板 ID 的有序索引 |

### 4.2 `PaletteSourceRecord`

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `id` | string | 在所属数据集中唯一且稳定 |
| `name` | string | 调色板展示名称 |
| `colors` | string[4] | 恰好四个源颜色；必须为有效不透明颜色 |
| `tags` | string[]，可选 | 来源标签；保留展示原文 |

### 4.3 `GeneratedPalette`

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `schemaVersion` | string | 运行时产物版本 |
| `datasetId` | string | 必须引用所属数据集 |
| `id` | string | 与 `paletteIndex` 一致 |
| `name` | string | 展示名称 |
| `colors` | string[4] | 大写六位 HEX，保持源顺序 |
| `tags` | string[] | 归一化去重后的来源标签 |
| `searchText` | string | 构建时生成的检索文本；P1 使用 |
| `hueClasses` | string[] | 构建时生成的色相分类；P1 使用 |
| `lightnessClass` | string | `dark`、`balanced` 或 `bright` |
| `saturationClass` | string | `soft`、`balanced` 或 `vivid` |
| `meanLightness` | number | 未舍入的平均 OKLCH L，用于稳定排序 |
| `meanChroma` | number | 未舍入的平均 OKLCH C，用于稳定排序 |

### 4.4 `PaletteExportV1`

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `schemaVersion` | `"1"` | P1 JSON 导出格式版本 |
| `datasetId` | string | 来源数据集标识 |
| `sourceVersion` | string | 来源版本 |
| `paletteId` | string | 调色板标识 |
| `name` | string | 调色板名称 |
| `colors` | string[4] | 按原始顺序排列的大写 HEX |
| `license` | string | 来源许可证 |
| `attribution` | string | 归属说明 |

### 4.5 `ContrastResult`

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `foreground` | string | 颜色对中的前景色 HEX |
| `background` | string | 颜色对中的背景色 HEX |
| `ratio` | number | 使用完整精度计算的对比度 |
| `normalAA` | boolean | `ratio >= 4.5` |
| `normalAAA` | boolean | `ratio >= 7` |
| `largeAA` | boolean | `ratio >= 3` |
| `largeAAA` | boolean | `ratio >= 4.5` |

四色调色板共有六个无序颜色对。界面可以分别解释前景与背景，但不得把单个颜色对结果扩展为整个调色板的合规声明。

### 4.6 `TypographyLevelState`

| 字段 | 类型 | 有效值 |
| --- | --- | --- |
| `level` | string | `h1`～`h6`、`body`、`caption` |
| `fontSizePx` | number | 10～160，步长 1 |
| `fontWeight` | number | 100、200、300、400、500、600、700、800、900；统一使用预设值，不受当前字体实际文件档位限制 |
| `lineHeight` | number | 1.00～2.00，步长 0.05 |
| `letterSpacingEm` | number | -0.10～0.20，步长 0.01 |

默认值沿用 Feature Design 中确认的八层级参数，其中 400/600 是固定预设值。初始化或切换字体时保持预设状态不变，由浏览器按照 CSS 字体匹配规则完成实际渲染。控件输入在进入状态前钳制到有效范围，不以格式化字符串参与后续计算。

### 4.7 `SessionFont`

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `familyName` | string | 会话内生成的非持久名称，不显示本地路径 |
| `fileName` | string | 仅用于当前界面提示 |
| `format` | string | `woff2`、`woff`、`ttf` 或 `otf` |
| `sizeBytes` | number | 不得超过 20 MiB |
| `fontFace` | FontFace | 当前文档内已加载字体对象 |
| `status` | string | `loading`、`ready` 或 `error` |

字体二进制、对象引用和预览状态不得进入持久存储、日志或分析事件。

### 4.8 `TypefaceMetadata`

每个随应用打包的 typeface 使用一个 JSON 对象保存元数据。字段结构设计来源于 [Google Fonts 字体元数据说明](https://github.com/googlefonts/googlefonts.github.io/blob/main/gf-guide/metadata.md)及其字体目录中的 `METADATA.pb`。Google Fonts 使用 Protocol Buffer 文本格式保存字体家族元数据；ChromaType 采用其中与当前项目相关的字段，并转换为标准 JSON：重复的 `fonts { ... }` 映射为对象数组，重复的 `subsets: "..."` 映射为字符串数组。

该来源仅用于元数据结构设计。ChromaType 不在运行时连接 Google Fonts、调用 Google Fonts API 或加载其远程字体资源，也不会自动跟随上游字段变化；项目自身的 JSON 结构和构建校验是实现基线。

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `name` | string | typeface 名称；必填 |
| `family` | string | 可选；ChromaType 卡片显示的上层字族，如 `IBM Plex` |
| `type` | string | 可选；ChromaType 卡片显示的字型，如 `sans`、`serif`、`mono` 或 `sans condensed` |
| `designer` | string | 设计者或设计团队名称；必填 |
| `license` | string | 开放许可证代码，例如 `APACHE2`；保留项目登记值，不自动改写，并与许可证原文一致 |
| `category` | string | 大写字体分类代码，例如 `DISPLAY` |
| `date_added` | string | 加入项目的日期，格式为 `YYYY-MM-DD` |
| `fonts` | `TypefaceFont[]` | 该 typeface 随应用打包的一个或多个字体文件；不得为空 |
| `subsets` | string[] | 字符子集，例如 `latin`、`menu` |
| `source` | `TypefaceSource` | 固定来源仓库和提交 |

`TypefaceFont`：

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `name` | string | 字体家族名称 |
| `style` | string | MVP 固定为 `normal` |
| `weight` | number | 100、200、300、400、500、600、700、800 或 900；同一 typeface 内唯一 |
| `filename` | string | 打包字体文件的精确文件名，必须能解析到实际文件 |
| `post_script_name` | string | PostScript 名称 |
| `full_name` | string | 字体完整名称 |
| `copyright` | string | 字体版权原文 |

`TypefaceSource`：

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `repository_url` | string | 字体来源仓库 URL |
| `commit` | string | 构建所依据的固定提交哈希 |

合法 JSON 示例：

```json
{
  "name": "Chewy",
  "designer": "Sideshow",
  "license": "APACHE2",
  "category": "DISPLAY",
  "date_added": "2011-01-06",
  "fonts": [
    {
      "name": "Chewy",
      "style": "normal",
      "weight": 400,
      "filename": "Chewy-Regular.ttf",
      "post_script_name": "Chewy-Regular",
      "full_name": "Chewy Regular",
      "copyright": "Copyright (c) 2010 by Font Diner, Inc DBA Sideshow. All rights reserved."
    }
  ],
  "subsets": ["latin", "menu"],
  "source": {
    "repository_url": "https://github.com/librefonts/chewy",
    "commit": "7fae11600a5c13c94a0780ec22ae5309264c43d0"
  }
}
```

该示例只定义数据结构，不表示 Chewy 属于 MVP 内置字体清单。MVP 仍使用已确认的 IBM Plex 字族；其 JSON 必须使用相同字段结构并记录实际文件、许可证与来源提交。

### 4.9 `TypefaceChecksumManifest`

`checksums.sha256` 不扩展用户已确认的 typeface 元数据 JSON 字段。文件采用 UTF-8、LF 和常见 SHA-256 清单格式，每行记录 64 位小写十六进制摘要、两个空格及文件名，并按文件名字典序排列：

```text
<sha256>  <filename>
```

构建只接受 `metadata.json` 中声明且同时存在于校验清单的字体文件。缺少条目、存在未声明文件、摘要不匹配或文件名不一致均为构建错误。

### 4.10 `TypefaceManifest`

构建为全部内置字体生成 `public/generated/fonts/manifest.json`。单项 `metadata.json` 是字体事实来源；全局清单只保存运行时发现、排序和按需加载需要的派生摘要，不得成为第二份人工维护的元数据。

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `schemaVersion` | string | 清单结构版本；MVP 固定为 `1` |
| `defaultTypefaceId` | string | 默认 typeface；MVP 固定为 `ibm-plex-sans-sc`，必须引用 `typefaces` 中一项 |
| `typefaces` | `TypefaceManifestEntry[]` | 按产品显示顺序排列；至少一项且 `id` 唯一 |

`TypefaceManifestEntry`：

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `id` | string | 稳定、小写、连字符分隔的 typeface 标识；与目录名一致 |
| `name` | string | 从对应 `metadata.json.name` 派生 |
| `family` | string | 可选；从对应 `metadata.json.family` 派生，缺失时不生成该键 |
| `type` | string | 可选；从对应 `metadata.json.type` 派生，缺失时不生成该键 |
| `metadataPath` | string | 相对于应用 `base` 的元数据路径，不以 `/` 开头 |
| `license` | string | 从对应 `metadata.json.license` 派生 |
| `category` | string | 从对应 `metadata.json.category` 派生 |
| `styles` | string[] | 对 `metadata.json.fonts[].style` 去重并稳定排序；MVP 为 `["normal"]` |
| `weights` | number[] | 对 `metadata.json.fonts[].weight` 去重并升序排列；值限于 `[100, 200, 300, 400, 500, 600, 700, 800, 900]` |

MVP 示例：

```json
{
  "schemaVersion": "1",
  "defaultTypefaceId": "ibm-plex-sans-sc",
  "typefaces": [
    {
      "id": "ibm-plex-sans-sc",
      "name": "IBM Plex Sans SC",
      "family": "IBM Plex",
      "type": "sans",
      "metadataPath": "fonts/ibm-plex-sans-sc/metadata.json",
      "license": "OFL",
      "category": "SANS_SERIF",
      "styles": ["normal"],
      "weights": [400, 500, 600, 700]
    }
  ]
}
```

示例只展示单个条目的结构。实际 MVP 清单以 IBM Plex Sans SC 为默认项；其他首发字体和显示顺序由 `FONT-ISSUE-001` 固定。构建时间、绝对 URL、本地文件系统路径、字体二进制内容和用户会话字体不得写入清单。相同输入与锁定依赖必须生成字节级一致的清单。

### 4.11 `I18nResourceSet`

| 字段 | 类型 | 约束与含义 |
| --- | --- | --- |
| `locale` | string | MVP 固定为 `zh-CN` |
| `namespace` | string | `common`、`palettes`、`typography`、`about` |
| `messages` | object | 语义化层级键到界面文案的映射 |

## 5. 软件域设计

### 5.1 软件应用域图

```mermaid
flowchart TB
    Shell[应用壳域] --> Palette[调色板域]
    Shell --> Typography[字体预览域]
    Shell --> I18n[国际化组件]
    Palette --> Color[共享色彩适配器]
    Palette --> Export[共享复制与导出适配器]
    Typography --> FontAPI[浏览器字体适配器]
    Build[构建数据域] --> RuntimeData[只读调色板产物]
    RuntimeData --> Palette
    Delivery[质量与交付域] --> Build
    Delivery --> Shell
```

### 5.2 软件应用域

#### 5.2.1 应用壳域

**职责：** 启动应用、装配路由和国际化、提供全局导航、错误边界、主题基础变量和通用可访问状态。  
**需求：** `PR-A11Y-003`、`PR-I18N-001`。  
**边界：** 不保存调色板或字体业务状态。

##### 5.2.1.1 路由组件

**输入：** URL hash、路径参数、查询参数。  
**输出：** 七个页面之一，或未找到状态。
**依赖：** React Router `HashRouter`。  
**失败行为：** 无效 `datasetId` 或 `paletteId` 显示本地化未找到状态及返回入口，不引发应用级崩溃。

##### 5.2.1.2 国际化组件

**输入：** 构建时导入的四个 `zh-CN` 命名空间。  
**输出：** React 组件使用的 `t` 函数和当前语言配置。  
**配置：** `lng` 与 `fallbackLng` 均为 `zh-CN`；`saveMissing` 为 `false`；不注册浏览器语言检测器和远程 backend。  
**失败行为：** 开发环境输出缺失键警告并显示键名；构建校验发现缺失键时失败。

#### 5.2.2 调色板域

**职责：** 读取按来源隔离的只读数据，完成数据集选择、调色板浏览、详情、色值格式化、对比度、复制和导出。  
**需求：** `PR-PAL-001`～`PR-PAL-005`、`PR-A11Y-001`、`PR-A11Y-002`、`PR-EXP-001`～`PR-EXP-003`。  
**边界：** 不读取字体预览状态，不修改运行时数据，不跨数据集合并结果。

##### 5.2.2.1 调色板仓储与查询组件

**目的：** 从 `public/generated/palettes/` 读取索引和当前数据集产物，并向 UI 提供稳定查询接口。  
**输入：** `datasetId`、可选搜索/筛选/排序条件、批次序号。  
**输出：** 数据集元数据、匹配总数、当前批次调色板。  
**状态：** 首批和后续每批 24 个；同一数据集内查询；稳定排序在相同值时保留源顺序。  
**失败行为：** 网络或整体文件解析失败返回可重试状态；空结果与加载失败必须区分。运行时防御性校验发现单条调色板损坏时隔离该记录、继续提供其余有效记录，并显示数据完整性提示；manifest 或数据集索引损坏时停止加载该数据集。

###### 5.2.2.1.1 切换数据集

1. 从路由读取目标 `datasetId`。
2. 清除上一数据集的查询条件、批次和滚动恢复状态。
3. 加载目标 manifest 与调色板产物。
4. 校验路由标识与产物标识一致。
5. 展示首批 24 个结果或明确错误/空状态。

**需求覆盖：** `PR-PAL-001`、`PR-PAL-005`。

##### 5.2.2.2 色彩计算组件

**目的：** 为显示、复制、筛选派生和对比度提供与 UI 解耦的纯函数接口。  
**输入：** 规范化 HEX 或内部完整精度颜色。  
**输出：** RGB、HSL、OKLCH、sRGB 映射信息、对比度结果。  
**依赖：** `colorjs.io@0.7.1` 的 `colorjs.io/fn` 入口，仅允许由 `src/shared/color/adapter.ts` 导入。UI、构建脚本和其他业务模块不得直接使用 Color.js 对象或返回结构。

**适配器能力：** 解析不透明颜色；转换 RGB、HSL 和 OKLCH；检查并映射到 sRGB；计算 WCAG 对比度。色域映射固定使用 `srgb` 目标和 `css` 方法。

**格式化边界：** Color.js 提供完整精度数值；项目适配器或上层格式化器负责大写 HEX、位数限制和末尾零删除，不使用格式化结果参与后续计算。

**输入限制：** MVP 拒绝带 Alpha 的颜色输入或产物，不以丢弃 Alpha 的方式静默接受。
**失败行为：** 构建时非法颜色直接报错；运行时遇到损坏产物时返回显式错误，不猜测修复。

##### 5.2.2.3 复制与导出组件

**目的：** 将当前调色板转换为剪贴板文本或下载文件。  
**输入：** 一个调色板、所属数据集元数据、目标格式。  
**输出：** 单色文本、整组文本、CSS Variables；P1 输出 JSON、Tailwind 或 PNG。  
**失败行为：** Clipboard 拒绝时展示可选择文本；图片导出时字体未完成加载则阻止导出并提示。

P1 Tailwind 目标明确标记为 Tailwind CSS v4。序列化器生成来源注释和顶层 `@theme` 块，不在片段中重复生成 `@import "tailwindcss";`；调用方可将片段加入已经导入 Tailwind 的 CSS 入口。导出不得包含 `--color-*: initial` 或等价重置，以免移除默认主题颜色。

#### 5.2.3 字体预览域

**职责：** 管理内置字体卡片目录、字体详情、单个会话字体、预览文本、预设字重样张、八个排版层级和观察模式。
**需求：** `PR-TYP-001`～`PR-TYP-006`。
**边界：** 不读取调色板颜色，不使用运行时远程字体服务，不持久化用户文件或参数。

##### 5.2.3.1 字体目录与会话字体组件

**内置字体：** IBM Plex Sans SC 为默认项，目录还可包含其他通过门禁的开放字体；每项只登记实际打包的 normal 静态 WOFF2 和常见字重。
**内置字体目录：** 进入字体模块时先读取 `public/generated/fonts/manifest.json`，据此按稳定顺序生成卡片。卡片统一设置为 Regular 400 渲染固定中西文样张，不要求存在独立的 400 文件。卡片显示名称及可选的 `family`、`type`，并链接到 `#/typography/:typefaceId`。详情按 `metadataPath` 读取完整来源、版权与文件信息，并以九个预设字重渲染；浏览器只请求当前 typeface 为这些预设匹配到的实际文件。单项 JSON 中列出的 `filename` 必须与打包文件一一对应。

**会话字体输入：** 一个 `.woff2`、`.woff`、`.ttf` 或 `.otf` 文件，最大 20 MiB。  
**处理：** 先检查扩展名与大小，再读取 `ArrayBuffer` 并创建 `FontFace`；加载成功后加入 `document.fonts`。选择新文件时移除旧 `FontFace` 并释放引用。  
**失败行为：** 保持当前内置字体或回退栈，显示错误，不清空其他预览状态。

##### 5.2.3.2 排版预览状态组件

**拥有状态：** 当前预设/文本、当前字体资源加载状态、聚焦预设字重与字号、八个层级参数、浅色/深色观察模式。
**文本预设：** 中文、English、中英混排、U+0020～U+007E 可打印 ASCII；默认中文；应用预设前提示覆盖已编辑文本。
**恢复：** 支持恢复当前层级或全部层级默认值。  
**会话字体限制：** 用户字体按 400 注册，但样张与控制仍统一使用九个预设值；预设值不得被描述为用户文件原生字重。变量字体轴和多文件用户字族留待后续版本。

#### 5.2.4 构建数据域

**职责：** 验证固定版本源数据、生成派生字段、输出按来源隔离的确定性运行时产物和诊断报告。  
**需求：** `PR-PAL-001`、`PR-PAL-004`、数据与内容要求。  
**触发：** `npm run build:palettes`，并作为应用构建的前置步骤。

##### 5.2.4.1 数据校验器

**Schema 校验：** 必填字段、类型、四色数量和基本格式。  
**业务校验：** 数据集与调色板 ID 唯一、归属一致、颜色可解析、许可证和归属字段存在。  
**结果：** 错误终止构建；警告允许继续；终端摘要和 JSON 报告记录来源、位置、问题和严重级别。

##### 5.2.4.2 调色板编译器

**处理顺序：** 读取 → 校验 → 规范化 → 色彩派生 → 标签归一化 → 按来源输出。  
**确定性：** 相同输入必须生成相同数据内容；构建时间只写入独立报告，不写入运行时数据集。  
**输出：** 数据集索引及每个来源独立的 JSON 文件。

#### 5.2.5 质量与交付域

**职责：** 在合并与发布前执行静态检查、单元测试、组件测试、生产构建和部署。  
**需求：** 非功能需求、MVP 发布验收。  
**目标流水线：** `npm ci` → lint → i18n 校验 → 调色板编译 → 字体校验与全局 manifest 生成 → 单元/组件测试 → 应用构建 → Playwright/axe 浏览器验收 → Lighthouse CI → Pages artifact → deploy。任一步失败均不得发布新产物。

### 5.3 测试设计

| 测试层级 | 覆盖内容 | 目标工具 |
| --- | --- | --- |
| 单元测试 | 色值格式化、对比度、OKLCH 分类、排序稳定性、CSS/JSON/Tailwind v4 序列化、参数钳制 | Vitest |
| Schema/构建测试 | 有效数据、非法颜色、重复 ID、跨数据集引用、缺失许可、字体白名单/SHA-256、全局字体 manifest、确定性输出 | Vitest + 构建脚本 |
| 组件测试 | 数据集选择、复制降级、字体错误、参数恢复、i18n 缺失键、键盘操作 | Testing Library |
| 路由测试 | 七个 Hash 路由、无效 ID、刷新详情、查询参数恢复 | React Router 测试环境 |
| 浏览器验收 | 320px、稳定版/前一主版本浏览器、真实 Clipboard 与 FontFace、键盘流程 | Playwright Test + 人工审查 |
| 自动无障碍检查 | 七个页面及关键展开、错误、空数据和加载完成状态中的 WCAG 2.2 A/AA 可检测规则 | `@axe-core/playwright` |
| 性能验收 | 五个代表性路由、Slow 4G、4 倍 CPU、冷/暖缓存、Core Web Vitals、TBT、资源体积和交互更新延迟 | Lighthouse CI + Playwright Test |
| 发布冒烟 | `/chroma-type/` 资源、Hash 深链接、数据与字体文件、无阻断控制台异常 | Playwright Test + 部署后人工检查 |

色彩适配器至少包含以下固定回归：黑色与白色对比度为 `21:1`；HEX 与 RGB/HSL/OKLCH 转换满足显示精度；色域外颜色能够被识别并通过 `css` 方法映射到 sRGB；带 Alpha 输入被拒绝；构建分类使用未舍入数值。

Tailwind v4 导出至少验证：只生成四个 `--color-palette-*` 变量；变量顺序与调色板原始顺序一致；色值为大写六位 HEX；输出包含数据集、调色板、来源和许可证注释；结果可作为合法 CSS 解析；不包含 `@import`、JavaScript 配置或默认主题重置。

#### 5.3.1 Playwright 浏览器矩阵

| 项目 | 视口 | 用途 |
| --- | --- | --- |
| `chromium-desktop` | 1440 × 900 | 桌面主流程、剪贴板、字体与视觉基线 |
| `firefox-desktop` | 1440 × 900 | Firefox 功能与键盘回归 |
| `webkit-desktop` | 1440 × 900 | WebKit 功能与键盘回归 |
| `chromium-mobile` | 360 × 800，DPR 2 | 移动布局与触控目标 |
| `chromium-compact` | 320 × 800 | 最小支持宽度与内容回流 |

自动化必须覆盖七个 HashRouter 页面、无效路由和无效 `typefaceId`、数据集选择、无限滚动及“加载更多”、调色板格式切换、复制成功与降级、字体卡片目录、预设字重样张、内置/会话字体加载、排版参数、观察模式和恢复默认值。键盘用例至少覆盖 Tab、Shift+Tab、Enter、Space、Escape、对话框关闭后的焦点恢复，以及全部核心操作不存在仅悬停入口。

视觉回归只在固定 CI 系统的 Chromium 中为 320px、768px 和 1440px 生成基线，避免不同操作系统和浏览器字体栅格化导致无效差异。失败时保留截图、视频、控制台输出和 Playwright trace；trace 使用 `on-first-retry`，不得上传第三方服务。Playwright 随包浏览器用于持续集成；候选版本仍需在可获得的当前稳定版和前一主版本真实浏览器中执行发布冒烟。

#### 5.3.2 axe-core 规则与例外

axe 扫描使用 `wcag2a`、`wcag2aa`、`wcag21a`、`wcag21aa` 和 `wcag22aa` 标签，并在页面稳定及菜单、对话框、加载完成、错误和空数据等关键状态展开后执行。所有检测到的 A/AA 违规均阻止发布，不按 impact 等级放行；`incomplete` 结果进入人工复核。

禁止页面级或大范围 `exclude()`。临时例外必须精确记录规则 ID、元素选择器、影响、原因、关联 GitHub Issue 和移除条件；无关联事项的例外不得合并。完整 JSON 结果保存为 CI artifact，不发送到第三方。

#### 5.3.3 Lighthouse CI 与人工发布检查

Lighthouse CI 使用第 9.1 节的五个路由、五次采样、Slow 4G、4 倍 CPU 和资源预算，执行本地 `collect` 与 `assert`。LCP、CLS、TBT 及资源体积直接作为构建断言；INP 和具体交互延迟由 Playwright 的真实交互场景补充。报告保存为 GitHub Actions artifact，不使用 Lighthouse CI 临时公共上传服务。

每个 MVP 候选版本至少人工验证一次：Chrome 与 Firefox 的真实 200% 缩放；仅键盘完成调色板和字体两条核心流程；Windows Chrome + NVDA 的标题、表单名称、错误信息和 live region 冒烟；`prefers-reduced-motion`；浅色/深色系统主题；真实剪贴板；本地字体文件。自动化通过不代表 WCAG 2.2 Level AA 整体合规，人工发现的阻断问题同样阻止发布。

## 6. 数据设计

### 6.1 持久/静态数据

#### 6.1.1 调色板源数据

每个来源使用 `data/palettes/<datasetId>/` 独立目录，包含 manifest、调色板源记录和许可证原文。源数据固定版本并进入版本控制；普通构建不在网络上抓取最新数据。

#### 6.1.2 运行时调色板数据

`public/generated/palettes/` 包含一个数据集索引和各来源独立 JSON。应用必须先选择数据集，再加载该来源内容。运行时对象视为不可变；复制和导出均携带数据集归属。

#### 6.1.3 字体资源与元数据

内置字体文件、许可证和 typeface 元数据随构建产物发布。每个 typeface 的 `metadata.json` 使用第 4.8 节结构；`date_added` 记录其加入项目的日期，`license` 与同目录开放许可证原文一致，`fonts` 至少登记一个 normal WOFF2，并且只使用 100～900 的常见百位字重。`post_script_name`、`full_name`、`copyright` 与 `subsets` 必须从所固定的上游文件及官方资料抄录，不得由文件名猜测。

全部单项资源通过校验后，构建按第 4.10 节生成 `public/generated/fonts/manifest.json`。清单中的名称、许可证、分类、样式和字重必须从单项元数据派生；`metadataPath` 必须在 `/chroma-type/` base 下解析到实际文件；任何目录、元数据、许可证、校验和或字体文件错误都必须阻止清单生成。应用不得通过扫描目录发现字体，也不得维护另一份手写 TypeScript 字体数组。

已验证的 IBM Plex 初始基线：

| Typeface | 官方包版本 | 来源提交（完整 SHA） | 已验证文件数 |
| --- | --- | --- | ---: |
| IBM Plex Sans SC | `@ibm/plex-sans-sc@1.1.0` | `222657a016f31e6d913ede88520de7dec84dc81b` | 4 |
| IBM Plex Serif | `@ibm/plex-serif@2.0.0` | `434af578549afcfdabd281f386e0ff7314fd20b0` | 4 |
| IBM Plex Mono | `@ibm/plex-mono@2.5.0` | `2f9ba1b25957d958db71a849e85d72e3ecfb845a` | 4 |
| IBM Plex Sans Condensed | `@ibm/plex-sans-condensed@2.0.0` | `bb3ab6404e1881ea286f8742dc839e09057db6dd` | 4 |

已核验文件基线（400/500/600/700）：

| Typeface | 字重 | 文件名 | 字节数 | SHA-256 |
| --- | ---: | --- | ---: | --- |
| IBM Plex Sans SC | 400 | `IBMPlexSansSC-Regular.woff2` | 3,813,972 | `dc51399ce38f7200806df891476d7216a81c8aede47284e421a54413608c407c` |
| IBM Plex Sans SC | 500 | `IBMPlexSansSC-Medium.woff2` | 3,982,736 | `e0b63393631466eaca682444a0734eac6f3d6e9667d133e50ae1eeafae525cb6` |
| IBM Plex Sans SC | 600 | `IBMPlexSansSC-SemiBold.woff2` | 4,020,292 | `31c2e2375deec6d2ea3d371bec2d3cb2bfe43a51a9e8af986d5b25cd7cb279d3` |
| IBM Plex Sans SC | 700 | `IBMPlexSansSC-Bold.woff2` | 3,874,964 | `359d084a1aa6a4376bd6544d154c0aa0ba2c7d1e8866aca2ef5cf7626c0465f5` |
| IBM Plex Serif | 400 | `IBMPlexSerif-Regular.woff2` | 69,400 | `024ebce13cec984b46e350dd85fa7c01105c777e116bfe95f097ad7fa93f39f2` |
| IBM Plex Serif | 500 | `IBMPlexSerif-Medium.woff2` | 73,052 | `f66376aeb33a5b32116558e0de53b76b48531f6388e352aeeb35ad82ea05cfaa` |
| IBM Plex Serif | 600 | `IBMPlexSerif-SemiBold.woff2` | 73,440 | `030d808e82f99ebe5c21d50745bd06e5ce16ad9e94b360f5adcc19362beb5344` |
| IBM Plex Serif | 700 | `IBMPlexSerif-Bold.woff2` | 69,300 | `3b9eb99793dd9fed419aaf1af03559ea28bac17b7cb6146e7f8fc3db813621fe` |
| IBM Plex Mono | 400 | `IBMPlexMono-Regular.woff2` | 49,248 | `ba204497f16b6d334cee9d1e963a831b73e3a56e1d6300a8489d18df7214b350` |
| IBM Plex Mono | 500 | `IBMPlexMono-Medium.woff2` | 50,400 | `33faf307fa6031fb4062276d7320a6d632de890cbb347576fd80cfa01077bc25` |
| IBM Plex Mono | 600 | `IBMPlexMono-SemiBold.woff2` | 50,600 | `6a825b4824c01cbb401e829e5a066a1818411bcb3538b5a5792c5ca9b82343c3` |
| IBM Plex Mono | 700 | `IBMPlexMono-Bold.woff2` | 50,380 | `ea576f38d05cc44cca48c45314984beb8cc1d2b886f58e1dce99f15dc344eb1d` |
| IBM Plex Sans Condensed | 400 | `IBMPlexSansCondensed-Regular.woff2` | 63,228 | `a71a56e516751883cb7877112d39f9c13b92c2dc15caaf00277b7f9d941d673a` |
| IBM Plex Sans Condensed | 500 | `IBMPlexSansCondensed-Medium.woff2` | 65,888 | `eb93da02ace70c39e4c4e811b8b02dd5f5d4804d186202d6668bea60d22f57d0` |
| IBM Plex Sans Condensed | 600 | `IBMPlexSansCondensed-SemiBold.woff2` | 66,040 | `385a082a1eac88343eab01fb6746be04b7175dacaf4550b17dee76ea0f78126d` |
| IBM Plex Sans Condensed | 700 | `IBMPlexSansCondensed-Bold.woff2` | 63,344 | `e1481c7a925b4bfb31bcbff09182b43d5f1c1eab7834a2b6ac51ac75b8c3f9a1` |

上述 16 个既有文件合计 16,436,284 字节，其校验值继续有效，但只构成 IBM Plex 的已验证初始基线，不代表完整 MVP 白名单，也不要求其他字体提供相同档位。`FONT-ISSUE-001` 必须确定完整首发目录，并记录每个 typeface 的固定来源、开放许可证、实际字重、文件名、字节数、SHA-256 和目录合计体积；该事项关闭前字体构建不得通过发布门禁。构建必须验证元数据、唯一字重、文件白名单、字节数、SHA-256、固定来源提交和对应许可证原文。字体目录以预设 400 触发当前卡片所需资源，详情以九个预设值渲染并只加载浏览器为当前 typeface 匹配到的文件，不预取其他 typeface 文件。

#### 6.1.4 翻译资源

翻译资源位于 `src/i18n/locales/zh-CN/` 并由模块直接导入，MVP 不发起翻译资源网络请求。

#### 6.1.5 用户持久数据

不适用。MVP 不创建收藏、最近使用、偏好、账号或其他用户持久数据。

### 6.2 瞬态/动态数据

- React 局部状态保存页面内交互值；
- URL 路径保存活动数据集和调色板；
- P1 查询参数保存调色板搜索、筛选和排序条件；
- 内存保存批次、滚动恢复、预览文本、排版参数和当前会话字体；
- 导出所需 Blob/Object URL 在下载完成或组件卸载后释放；
- 页面刷新后不承诺恢复字体文件、预览文本或排版参数。

### 6.3 外部接口数据

MVP 没有业务 API 数据交换。外部数据边界包括：

- 构建时纳入仓库的开放调色板数据、许可证和归属说明；
- 构建时纳入仓库的 IBM Plex 字体和 OFL 许可证；
- 用户主动选择的本地字体二进制，仅在当前浏览器文档中读取；
- 用户主动生成并保存的文本、JSON 或图片导出物；
- GitHub Pages 提供静态资源和可能存在的平台基础访问日志。

### 6.4 数据转换

#### 6.4.1 调色板构建转换

```mermaid
flowchart LR
    A[来源目录与 manifest] --> B[Schema 校验]
    B --> C[业务规则校验]
    C --> D[HEX 规范化]
    D --> E[OKLCH 派生]
    E --> F[标签归一化]
    F --> G[来源隔离 JSON]
    B --> H[诊断报告]
    C --> H
```

标签处理仅去除首尾空格、合并连续空白并对英文忽略大小写去重；展示仍保留来源原文，不自动翻译或合并近义词。

#### 6.4.2 色彩分类

| 派生值 | 规则 |
| --- | --- |
| 明度 | 四色 OKLCH L 平均值；`< 0.40` 深色，`0.40 ≤ L < 0.70` 均衡，`≥ 0.70` 明亮 |
| 鲜艳程度 | 四色 OKLCH C 平均值；`< 0.06` 柔和，`0.06 ≤ C < 0.15` 均衡，`≥ 0.15` 鲜艳 |
| 无彩色 | 单色 C `< 0.02`，不参与色相分类；四色均满足时标记无彩色 |
| 多色 | 至少包含三个不同有彩色色相分类 |
| 红 | H 位于 `[15°, 45°)` |
| 橙 | H 位于 `[45°, 75°)` |
| 黄 | H 位于 `[75°, 115°)` |
| 绿 | H 位于 `[115°, 170°)` |
| 青 | H 位于 `[170°, 220°)` |
| 蓝 | H 位于 `[220°, 280°)` |
| 紫 | H 位于 `[280°, 325°)` |
| 粉 | H 位于 `[325°, 360°)` 或 `[0°, 15°)` |

分类属于产品筛选口径，不声明为颜色科学标准。排序使用未舍入数值，相同值保持源数据顺序。

#### 6.4.3 色值显示转换

- HEX：大写 `#RRGGBB`；
- RGB：三个 0～255 整数，使用空格分隔；
- HSL：各数值最多 1 位小数；
- OKLCH：L 为百分比且最多 1 位小数，C 最多 3 位，H 最多 1 位；
- 去除无意义末尾零；
- 内部保留完整精度，不以显示结果执行连续转换；
- 超出 sRGB 时标记并输出映射后的 sRGB 结果；
- 不接受或输出 Alpha。

#### 6.4.4 CSS Variables 生成

CSS 导出按照调色板原始顺序生成 `--palette-color-1` 至 `--palette-color-4`，包裹在单个 `:root` 块内。输出使用大写 HEX，不依赖具体 CSS 框架。

#### 6.4.5 Tailwind CSS v4 主题片段生成

P1 Tailwind 导出使用 UTF-8 文本，按调色板原始顺序生成 `--color-palette-1` 至 `--color-palette-4`。片段以单行注释记录数据集、调色板、来源和许可证，随后输出顶层 `@theme` 块。色值固定为大写六位 HEX。该命名分别生成 `bg-palette-1`、`text-palette-1`、`border-palette-1` 等 Tailwind 工具类。

```css
/* Dataset: Example; Palette: Example 01; Source: example.org; License: CC0 */

@theme {
  --color-palette-1: #264653;
  --color-palette-2: #2A9D8F;
  --color-palette-3: #E9C46A;
  --color-palette-4: #F4A261;
}
```

序列化器不得生成 `@import "tailwindcss";`、`tailwind.config.js` 内容或默认主题重置。若未来需要支持 Tailwind CSS v3，必须作为独立导出目标设计，不得改变此 v4 格式的含义。

#### 6.4.6 会话字体转换

本地文件通过 `File.arrayBuffer()` 读取并传入 `FontFace`。系统不修改、转换或上传字体二进制。加载完成前不应用字体；失败时丢弃失败对象并保持先前有效字体。

## 7. 用户界面设计

### 7.1 用户界面设计总览

应用包含产品入口、数据集选择、数据集调色板、调色板详情、字体目录、字体详情和产品与来源信息七个页面。调色板与字体为并列一级入口。MVP 采用“中性工作室”设计系统：界面以中性、克制和内容优先为原则，不使用装饰性渐变、玻璃拟态或常驻装饰阴影。应用外壳不得从当前调色板提取主题色，调色板和字体模块也不得共享业务状态或视觉 Token。

共同约束：

- 从 320px 宽度起可完成核心任务；
- 触控目标最小 44 × 44 CSS px；
- 200% 缩放下不丢失内容或核心操作；
- 键盘焦点顺序与视觉顺序一致；
- 状态不能只用颜色表达；
- 无限滚动同时提供键盘可操作的“加载更多”后备入口；
- 英文后续加入时不得依赖固定中文字符宽度。

#### 7.1.1 字体与文字层级

- 应用界面字体使用 `"IBM Plex Sans SC", "IBM Plex Sans", system-ui, sans-serif`；
- 色值、代码和机器可读标识使用 `"IBM Plex Mono", ui-monospace, monospace`；
- 正文基准字号为 16px，行高为 1.5；辅助文本为 14px，行高为 1.4；
- 页面 H1 为 32px/1.2/600，区块 H2 为 24px/1.25/600，组件 H3 为 20px/1.3/600；
- 上述层级只用于应用界面，不覆盖字体预览域中可编辑的 H1～H6、Body 和 Caption 参数。

#### 7.1.2 主题与语义颜色

MVP 使用 `prefers-color-scheme` 跟随系统浅色或深色主题，不提供手动主题切换，也不持久化主题偏好。语义 Token 固定如下：

| Token | 浅色模式 | 深色模式 | 用途 |
| --- | --- | --- | --- |
| `--ui-bg` | `#F7F7F5` | `#161616` | 页面背景 |
| `--ui-surface` | `#FFFFFF` | `#222222` | 卡片、控件和内容表面 |
| `--ui-text` | `#161616` | `#F4F4F4` | 主文本 |
| `--ui-text-muted` | `#5C5C5C` | `#B8B8B8` | 次级文本 |
| `--ui-border` | `#D9D9D6` | `#444444` | 边框和分隔线 |
| `--ui-accent` | `#1F57C3` | `#8AB4FF` | 链接、主操作和选中状态 |
| `--ui-accent-hover` | `#17469E` | `#A8C7FF` | 指针悬停状态 |
| `--ui-focus` | `#0B6BCE` | `#8AB4FF` | 键盘焦点环 |
| `--ui-danger` | `#B42318` | `#FFB4AB` | 错误和危险状态 |

主文本、次级文本、强调色和危险色与规定背景的组合必须满足 WCAG 2.2 Level AA。颜色状态必须同时具有文本、图标、边框或语义属性之一，不得只以色相区别。

字体预览观察模式独立于应用主题：浅色观察模式固定使用背景 `#FFFFFF`、文本 `#161616`；深色观察模式固定使用背景 `#161616`、文本 `#F4F4F4`。系统主题变化不得修改这两组观察色。

#### 7.1.3 间距、布局与响应式规则

- 使用 4px 基础间距序列：4、8、12、16、24、32、48、64px；
- 页面内容最大宽度为 1200px，并水平居中；页面水平内边距在移动端、平板和桌面端分别为 16、24 和 32px；
- 布局断点固定为移动端 `<768px`、平板 `768～1023px`、桌面端 `≥1024px`；
- 调色板和数据集列表使用自适应网格，卡片最小宽度为 256px；可用宽度不足时退化为单列；
- 字体目录使用 DOM 顺序稳定的响应式瀑布流；桌面端字体详情控制区位于预览区旁，移动端移至预览区上方并允许折叠；
- 320px 宽度与 200% 缩放下不得产生阻断核心任务的双向滚动、遮挡或裁切。

#### 7.1.4 组件视觉与交互基线

- 输入控件和按钮使用 8px 圆角；卡片、对话框和浮层使用 12px 圆角；
- 卡片默认使用 1px 边框且无阴影；阴影只用于需要表达层级的对话框、菜单和浮层；
- 按钮、图标按钮和交互控件的最小高度或点击区域为 44px；
- 键盘焦点使用 2px 实线焦点环和 2px 外偏移，不得以移除轮廓作为默认样式；
- 状态过渡限于颜色、透明度和必要的轻量位移，持续时间为 120～180ms；在 `prefers-reduced-motion: reduce` 下取消非必要运动；
- 复制、加载、空数据、错误和完成状态使用可见文本，并通过适当的 live region 向辅助技术播报；
- 首批基础组件包括应用外壳、页头与导航、按钮、图标按钮、输入框、文本域、选择器、范围控件、分段控件、数据集卡片、调色板卡片、色块、信息面板、折叠区、状态提示、对话框和代码块。

#### 7.1.5 Token 实现与验收

设计 Token 在 `src/styles/tokens.css` 中维护，以 `--ui-*`、`--space-*` 和 `--radius-*` 命名，并通过 Tailwind CSS v4 `@theme` 映射为应用工具类。调色板数据不得写入 `--ui-*` 或应用外壳样式；P1 调色板导出的 `--color-palette-*` 仅属于导出文本，不参与应用主题。

MVP 不要求另行提供 Figma 稿。设计系统以本文 Token、组件状态、响应式规则以及 320px、768px、1440px 三个视口的验收截图作为视觉基线。发布前必须验证浅色/深色主题、键盘焦点、200% 缩放、减少动态效果和字体观察模式隔离。

### 7.2 用户界面导航流

| 页面 | HashRouter 路由 | 主要职责 |
| --- | --- | --- |
| 产品入口 | `#/` | 进入调色板或字体目录 |
| 数据集选择 | `#/palettes` | 浏览来源、版本和许可摘要 |
| 数据集调色板 | `#/palettes/:datasetId` | 浏览当前来源的调色板 |
| 调色板详情 | `#/palettes/:datasetId/:paletteId` | 格式、复制、对比度、来源与导出 |
| 字体目录 | `#/typography` | 内置字体卡片瀑布流和会话字体入口 |
| 字体详情 | `#/typography/:typefaceId` | 元数据、四种文本、预设字重样张、字号/字重、层级参数和观察模式 |
| 产品与来源信息 | `#/about` | 隐私、数据集、字体、许可和归属 |

```mermaid
flowchart TD
    Home[产品入口 #/] --> Datasets[数据集选择 #/palettes]
    Datasets --> List[数据集调色板 #/palettes/:datasetId]
    List --> Detail[调色板详情 #/palettes/:datasetId/:paletteId]
    Detail --> List
    Home --> Type[字体目录 #/typography]
    Type --> TypeDetail[字体详情 #/typography/:typefaceId]
    Home --> About[产品与来源信息 #/about]
    Datasets --> About
    Type --> About
    TypeDetail --> Type
    TypeDetail --> About
```

### 7.3 用例与用户功能

#### 7.3.1 浏览并打开调色板

**用户目标：** 在单一来源中发现可复用的四色调色板。  
**入口：** `#/palettes`。  
**流程：** 选择数据集 → 加载首批 24 项 → 滚动或使用“加载更多” → 打开详情。  
**状态：** 加载中、失败/重试、空数据、加载更多、全部加载完成。  
**结果：** 进入带有有效 `datasetId` 和 `paletteId` 的详情页。  
**需求：** `PR-PAL-001`、`PR-PAL-003`。

#### 7.3.2 复制或导出调色板

**用户目标：** 获取单个色值、整组颜色或 CSS Variables。  
**入口：** 调色板卡片或详情。  
**流程：** 选择格式 → 生成文本 → 请求 Clipboard → 播报结果。Clipboard 不可用时展示可选择文本。  
**结果：** 保持原始颜色顺序，并保留来源边界。  
**需求：** `PR-PAL-002`、`PR-PAL-004`、`PR-EXP-001`。

#### 7.3.3 浏览字体并检查字重和排版层级

**用户目标：** 从内置字体卡片中选择一个 typeface，并使用预设或自定义文本检查九个预设字重、字号和语义层级。
**入口：** `#/typography`。  
**流程：** 浏览卡片 → 打开 `#/typography/:typefaceId` → 选择中文/English/中英混排/ASCII 或编辑文本 → 调整字重和字号 → 可选调整层级参数及观察模式。会话字体可从字体模块内另行选择。
**验证：** `typefaceId`、元数据与实际字体文件的一致性、文件扩展名、20 MiB 上限、浏览器字体加载结果和参数范围；预设字重不要求存在同值的独立文件。
**状态：** manifest/元数据加载中与失败、单个样张加载失败、当前字体、已编辑文本覆盖确认、字体未找到。
**需求：** `PR-TYP-001`～`PR-TYP-006`。

#### 7.3.4 检查颜色对比度

**用户目标：** 了解当前四色调色板内部颜色对的文本对比度。  
**入口：** 调色板详情。  
**流程：** 详情载入后计算六组颜色对 → 展示数值及普通/大文本 AA、AAA 状态 → 解释判定边界。  
**结果：** 用户得到颜色对级别信息，不得到整体调色板合规声明。  
**需求：** `PR-A11Y-001`。

## 8. 其他接口

### 8.1 IF-001 构建时文件接口

| 属性 | 设计 |
| --- | --- |
| 所有者 | ChromaType 仓库维护者 |
| 目的 | 将固定版本调色板来源编译为只读运行时数据 |
| 输入 | `data/palettes/<datasetId>/` 与 `schemas/` |
| 输出 | `public/generated/palettes/`、终端摘要、JSON 报告 |
| 协议 | 本地文件系统；不定义网络 API |
| 失败 | Schema 或业务错误使命令返回非零并阻止应用构建 |
| 版本 | 由 manifest 与产物 `schemaVersion` 表达 |

### 8.2 IF-002 Clipboard 接口

| 属性 | 设计 |
| --- | --- |
| API | `navigator.clipboard.writeText()` |
| 目的 | 复制色值、调色板和 CSS Variables |
| 输入 | 已格式化纯文本 |
| 安全边界 | 只在用户触发的操作中调用；需要安全上下文和浏览器许可 |
| 失败 | 捕获拒绝或不可用状态，展示可选择的纯文本，不自动重试 |

### 8.3 IF-003 File 与 FontFace 接口

| 属性 | 设计 |
| --- | --- |
| API | 文件选择控件、`File.arrayBuffer()`、`FontFace`、`document.fonts` |
| 目的 | 当前文档内预览用户本地字体 |
| 输入限制 | 单文件；woff2/woff/ttf/otf；最大 20 MiB |
| 数据流 | 用户设备 → 浏览器内存 → FontFaceSet；不离开设备 |
| 失败 | 拒绝无效文件、保留有效回退字体、显示本地化错误 |
| 清理 | 替换或卸载时从 FontFaceSet 移除并释放引用 |

### 8.4 IF-004 URL Hash 与查询参数接口

| 属性 | 设计 |
| --- | --- |
| 目的 | 静态托管下恢复页面、数据集、调色板、字体详情及 P1 查询条件 |
| 路径 | 第 7.2 节七个 HashRouter 路由 |
| 校验 | `datasetId`、`paletteId`、`typefaceId` 必须与构建产物匹配 |
| 失败 | 显示上下文未找到状态及对应稳定返回入口 |
| 隐私 | URL 不包含字体文件、预览文本或用户创作内容 |

### 8.5 IF-005 GitHub Pages 发布接口

| 属性 | 设计 |
| --- | --- |
| 触发 | `main` 分支更新或手动触发 |
| 构建 | GitHub Actions 执行锁定依赖安装、校验、测试和 Vite 生产构建 |
| 产物 | `dist/` |
| Vite base | `/chroma-type/`，自定义域名启用前需复核 |
| 权限 | workflow 只申请读取内容、写入 Pages 和 OIDC 部署所需权限 |
| 失败 | 不上传或部署失败构建，保留上一成功版本 |

### 8.6 外部业务接口

不适用。MVP 不调用后端业务 API、远程字体服务、翻译服务、分析服务或用户数据存储服务。

## 9. 额外设计特性与待确认事项

### 9.1 性能与容量策略

#### 9.1.1 测试环境基线

| 项目 | 基线 |
| --- | --- |
| 移动端视口 | 360 × 800 CSS px，DPR 2 |
| 移动端网络 | 150ms RTT、1.6Mbps 下载、750Kbps 上传、无模拟丢包 |
| 移动端 CPU | Lighthouse 模拟 4 倍降速，代表中端移动设备 |
| 桌面端视口 | 1440 × 900 CSS px |
| 浏览器 | 当前稳定版及前一主版本 |
| 缓存 | 发布门禁使用冷缓存；另执行一次暖缓存回归 |
| 测试对象 | 生产构建，由本地静态服务器或部署预览提供 |

发布门禁覆盖产品入口、数据集选择、含首批 24 项的代表性调色板列表、调色板详情和默认字体预览。每个路由在相同环境连续执行五次，以中位数判定加载预算；测试报告必须记录浏览器版本、性能工具版本、主机 Lighthouse BenchmarkIndex 和每次原始结果，避免跨主机结果被误当成直接可比数据。

#### 9.1.2 指标预算

| 指标 | MVP 发布预算 | 适用范围 |
| --- | ---: | --- |
| LCP | ≤ 2.5s | 五个代表性路由的冷缓存加载 |
| INP | ≤ 200ms | 定义的导航、加载更多、格式切换和参数调整交互 |
| CLS | ≤ 0.1 | 路由从开始加载到交互稳定，包括字体状态变化 |
| TBT | ≤ 200ms | 实验室加载阶段的响应性代理指标 |
| 单个主线程长任务 | ≤ 50ms | 启动、数据解析、颜色计算和交互处理 |
| 调色板格式切换或排版参数调整到画面更新 | ≤ 100ms | 4 倍 CPU 降速下的本地交互 |

LCP、INP 和 CLS 使用 Core Web Vitals 的“良好”阈值。MVP 不接入真实用户性能采集；若未来使用公开聚合字段数据，应分别按移动端和桌面端的第 75 百分位判断，并在引入任何站内采集前重新评审隐私要求。

#### 9.1.3 资源预算

| 资源 | 冷缓存预算 | 说明 |
| --- | ---: | --- |
| 首屏可执行 JavaScript | gzip 后 ≤ 200 KiB | 包含当前入口所需运行时代码 |
| 首屏 CSS | gzip 后 ≤ 50 KiB | 包含设计 Token 与当前入口样式 |
| 关键资源合计 | gzip 后 ≤ 300 KiB | HTML、JavaScript、CSS 和必要图标；不含异步字体与业务 JSON |
| 当前数据集首次响应 | gzip 后 ≤ 100 KiB | 仅加载当前来源；不得预取其他来源 |

构建报告必须分别列出压缩后的 JavaScript、CSS、JSON 和字体资源大小。超过任一预算时构建或发布门禁失败；不得通过把同一关键资源改名为异步资源规避预算。调色板列表按 24 项分批渲染，不一次创建全部卡片；数据按当前来源加载，不预先合并或预取其他来源。

#### 9.1.4 字体性能规则

IBM Plex Sans SC 的单个 WOFF2 文件为 3.8～4.0 MiB，不纳入 300 KiB 关键资源预算，但必须独立出现在构建报告中。应用界面的 IBM Plex Sans SC 使用 `font-display: optional`；慢速网络下允许持续使用已定义的系统回退字体，字体加载不得阻塞应用外壳、导航、数据浏览或控件显示，也不得造成应用外壳布局偏移。

首页和调色板页面不得加载仅供字体预览使用的字族或字重。字体目录只为可见卡片以预设 400 触发资源请求；字体详情以九个预设值渲染，只请求浏览器为当前 typeface 匹配到的实际样张文件，不得预取完整目录或其他 typeface 文件。加载期间显示明确状态，并允许用户继续编辑文本和参数。只有实际字体资源加载成功后，卡片或样张才可声明正在使用目标字体；预设值本身不得被描述为字体原生档位。单个 IBM Plex Sans SC WOFF2 的 25s 预算继续适用于其目录卡片；不同目录规模下首个可用样张和九个预设样张所需资源全部就绪预算由 `FONT-ISSUE-002` 在相同 Slow 4G 基线上确认。用户本地字体不产生网络传输，不计入资源预算，但仍必须遵守 20 MiB 文件上限和会话内单字体限制。

颜色和排版参数变化只执行本地计算，不发起网络请求。字体、路由模块以及非当前来源的数据必须按需加载；暖缓存回归用于确认重复访问不会重新下载具有有效缓存标识的静态资源。

### 9.2 待确认事项

| ID | 事项 | 影响 | 状态 |
| --- | --- | --- | --- |
| `ISSUE-003` | 进一步细化首发数据集功能，再确定开放数据集清单、固定版本、首发分配、编排规则和最终许可证审查结果 | 48 组内容、交互范围、归属和再分发 | 待处理 |
| `FONT-ISSUE-001` | 确定 IBM Plex 之外的完整首发内置字体清单，并固定每项的来源版本、开放许可证、实际字重、文件名、字节数、SHA-256 与目录合计体积 | 字体白名单、元数据、构建与发布门禁 | 待处理 |
| `FONT-ISSUE-002` | 以首发目录中资源最大的代表字体测量九个预设字重渲染所需资源的渐进加载，并确定首个样张、全部样张及部分失败的性能预算 | 字体详情性能门禁和加载状态 | 待处理 |

### 9.3 已确认事项

| ID | 决策 | 确认日期 |
| --- | --- | --- |
| `ISSUE-001` | 使用 `colorjs.io@0.7.1` 的 `colorjs.io/fn` 入口；通过项目色彩适配器封装，固定使用 sRGB 目标和 `css` 色域映射方法，并由项目代码执行格式化及 Alpha 限制。 | 2026-10-07 |
| `ISSUE-002` | 精确锁定 `tailwindcss@4.3.3` 与 `@tailwindcss/vite@4.3.3`；应用使用 Vite 插件和 CSS-first 配置；P1 导出使用 Tailwind CSS v4 顶层 `@theme` 变量，不包含 `@import`、v3 JavaScript 配置或默认主题重置。 | 2026-10-07 |
| `ISSUE-004` | 从 IBM Plex 官方发布包固定四个 typeface；原始基线使用 normal 400/500/600/700 的 16 个静态 WOFF2，并以独立 `checksums.sha256` 保存校验值。该基线继续有效，但不再定义完整字体目录。 | 2026-10-07 |
| `ISSUE-005` | 采用“中性工作室”设计系统；固定浅色/深色语义 Token、IBM Plex 界面字体、4px 间距序列、三档响应式布局和组件视觉基线；应用主题与调色板数据、字体观察模式保持隔离。 | 2026-10-07 |
| `ISSUE-006` | 采用 360 × 800、Slow 4G 和 4 倍 CPU 降速作为移动性能基线；固定 LCP ≤ 2.5s、INP ≤ 200ms、CLS ≤ 0.1、TBT ≤ 200ms 及资源体积预算，并为 IBM Plex Sans SC 采用非阻塞延迟加载和独立 25s 预览就绪预算。 | 2026-10-07 |
| `ISSUE-007` | 使用 Playwright Test 执行 Chromium、Firefox、WebKit、移动端和 320px 浏览器回归，使用 `@axe-core/playwright` 检查 WCAG 2.2 A/AA 可检测规则，使用 Lighthouse CI 执行性能门禁，并保留真实 200% 缩放、键盘和 NVDA 人工发布检查。 | 2026-10-07 |
| `ISSUE-008` | 固定 Node.js 24.12.0、npm 11.6.2 及第 3.2.1 节的应用和测试依赖版本；直接依赖不使用浮动范围，提交 `package-lock.json` 并在 CI 中使用 `npm ci`。 | 2026-10-07 |
| `ISSUE-009` | 字体模块采用卡片目录 → 字体详情结构；卡片使用固定中西文样张及名称/字族/字型页脚；详情提供中文、English、中英混排和 ASCII、自定义文本以及字重/字号控制。其“固定八字重”部分由 ISSUE-010 调整。 | 2026-10-08 |
| `ISSUE-010` | 内置字体目录不限于 IBM Plex；IBM Plex Sans SC 保持默认项。字重使用 100～900 的常见百位值。其“只展示实际档位”部分由 ISSUE-011 调整；完整首发目录仍由 `FONT-ISSUE-001` 固定。 | 2026-10-08 |
| `ISSUE-011` | 字体详情样张、字重控件和语义层级统一使用 100～900 九个预设值，不受当前字体实际文件档位限制；浏览器按 CSS 字体匹配规则渲染，界面不把预设值表述为字体原生档位。 | 2026-10-08 |

### 9.4 已延期能力

`PR-CLR-001`、`PR-CLR-002`、`PR-CLR-003`、`PR-CLR-004`、`PR-CLR-005` 对应的独立转换器、渐变、和谐色、图片取色和色盲模拟暂不设计组件或运行时入口。未来启用任一能力时，应先更新 PRD、Feature Design 和本文，再进入实现。

## 10. 参考资料

| 资料 | 用途 | 状态/日期 |
| --- | --- | --- |
| [ChromaType Product Requirements](Product-Requirements) | 产品范围、需求编号、验收标准和约束 | Draft，2026-10-06 |
| [ChromaType Feature Design](Feature-Design) | 功能流程、字段、页面和已确认决策 | Draft，更新至 2026-10-07 |
| [ChromaType Wiki 首页](Home) | 项目定位与计划技术栈 | 功能设计阶段 |
| 主仓库 `package.json`、`vite.config.ts`、`src/` | 当前实现与依赖基线 | 2026-10-07 检查 |
| [React Router HashRouter](https://reactrouter.com/api/declarative-routers/HashRouter) | Hash 路由机制 | 2026-10-07 检查 |
| [Vite：Deploying a Static Site](https://vite.dev/guide/static-deploy.html#github-pages) | GitHub Pages 的 `base` 与 Actions 部署方式 | 2026-10-07 检查 |
| [react-i18next：Getting Started](https://react.i18next.com/getting-started) | React 与 i18next 集成 | 2026-10-07 检查 |
| [i18next Namespaces](https://www.i18next.com/principles/namespaces) | 翻译资源命名空间 | 2026-10-07 检查 |
| [i18next Configuration Options](https://www.i18next.com/overview/configuration-options) | 语言回退和缺失键配置 | 2026-10-07 检查 |
| [MDN FontFace](https://developer.mozilla.org/en-US/docs/Web/API/FontFace) | 会话字体加载接口 | 2026-10-07 检查 |
| [MDN Clipboard.writeText](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard/writeText) | 剪贴板写入与失败边界 | 2026-10-07 检查 |
| [Google Fonts Metadata Guide](https://github.com/googlefonts/googlefonts.github.io/blob/main/gf-guide/metadata.md) | typeface 元数据字段及 `METADATA.pb` 语义来源 | 2026-10-07 检查 |
| [Google Fonts Repository README](https://github.com/google/fonts/blob/main/README.md) | 字体家族目录与 `METADATA.pb` 文件组织说明 | 2026-10-07 检查 |
| [IBM Plex](https://github.com/IBM/plex) | IBM Plex 官方字体仓库、字体家族与 OFL 授权 | 2026-10-07 检查 |
| [IBM Plex Releases](https://github.com/IBM/plex/releases) | 四个 typeface 的固定发布版本与标签提交 | 2026-10-07 检查 |
| [IBM Plex Sans SC License](https://github.com/IBM/plex/blob/master/packages/plex-sans-sc/LICENSE.txt) | SIL Open Font License 1.1 与保留字体名称 | 2026-10-07 检查 |
| [Color.js](https://github.com/color-js/color.js) | 色彩空间、TypeScript 类型与函数式入口 | 2026-10-07 检查 |
| [Color.js Gamut Mapping](https://colorjs.io/docs/gamut-mapping.html) | sRGB 与 CSS 色域映射方法 | 2026-10-07 检查 |
| [Color.js Contrast](https://colorjs.io/docs/contrast) | WCAG 对比度计算 | 2026-10-07 检查 |
| [Tailwind CSS：Using Vite](https://tailwindcss.com/docs/installation/using-vite) | Tailwind CSS v4 的 Vite 插件与样式入口配置 | 2026-10-07 检查 |
| [Web Vitals](https://web.dev/articles/vitals) | LCP、INP、CLS 的“良好”阈值与第 75 百分位判定方法 | 2026-10-07 检查 |
| [Lighthouse Network Throttling](https://github.com/GoogleChrome/lighthouse/blob/main/docs/throttling.md) | Slow 4G 网络参数、4 倍 CPU 降速和测试可比性限制 | 2026-10-07 检查 |
| [Playwright Browsers](https://playwright.dev/docs/browsers) | Chromium、Firefox、WebKit 和多项目浏览器配置 | 2026-10-07 检查 |
| [Playwright Accessibility Testing](https://playwright.dev/docs/accessibility-testing) | `@axe-core/playwright` 集成方式及自动检查边界 | 2026-10-07 检查 |
| [Playwright Trace Viewer](https://playwright.dev/docs/trace-viewer) | CI 失败 trace 的记录与本地诊断 | 2026-10-07 检查 |
| [axe-core API](https://github.com/dequelabs/axe-core/blob/develop/doc/API.md) | WCAG 2.0、2.1、2.2 A/AA 标签定义 | 2026-10-07 检查 |
| [Lighthouse CI Configuration](https://googlechrome.github.io/lighthouse-ci/docs/configuration.html) | 多次采样、指标断言与资源预算配置 | 2026-10-07 检查 |
| [npm Registry](https://registry.npmjs.org/) | 第 3.2.1 节固定包版本、peer dependency 与 Node engine 元数据 | 2026-10-07 检查 |
| [Tailwind CSS：Theme variables](https://tailwindcss.com/docs/theme) | `@theme`、`--color-*` 变量与生成工具类 | 2026-10-07 检查 |
| [Tailwind CSS package](https://github.com/tailwindlabs/tailwindcss/blob/main/packages/tailwindcss/package.json) | 已确认的 `4.3.3` 版本依据 | 2026-10-07 检查 |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | 产品可访问性发布基线 | 2026-10-07 检查 |

## 11. 术语表

| 术语 | 定义 |
| --- | --- |
| SDD | Software Design Document，软件设计说明书 |
| SPA | Single-Page Application，单页应用 |
| 数据集 | 单一来源的一组调色板及其来源、版本和许可证元数据 |
| 活动数据集 | 用户当前选择并浏览的唯一数据集 |
| 调色板 | 属于一个数据集的有序四色集合 |
| 构建产物 | 源数据经校验和派生处理后供运行时只读加载的文件 |
| 会话字体 | 用户本地选择、只在当前浏览器文档中使用且不持久化的字体 |
| i18n | 国际化文案与语言资源管理机制 |
| HashRouter | 将路由位置保存在 URL hash 中的客户端路由方式 |
| WCAG | Web Content Accessibility Guidelines；本项目目标为 2.2 Level AA |
| OKLCH | 用于颜色表示、分类和排序的感知均匀颜色空间 |
