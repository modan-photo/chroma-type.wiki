# Development Guide — ChromaType

| 字段 | 内容 |
| --- | --- |
| 版本 | 0.2 |
| 状态 | Draft |
| 日期 | 2026-10-08 |
| 适用范围 | ChromaType v0.1 本地开发、实现约束与提交前检查 |
| 主仓库 | `modan-photo/chroma-type` |
| 默认分支 | `main` |

## 1. 文档目的

本文面向 ChromaType 的开发者和维护者，说明如何在当前仓库上开始工作，以及代码逐步实现目标架构时必须遵守的模块、数据、依赖、测试和文档约束。

本文同时区分：

- **当前仓库事实**：现在已经存在并可以执行的文件、依赖和命令；
- **目标设计**：已由 SDD、模块设计、测试策略或部署设计确认，但尚未全部实现的结构；
- **待确认事项**：实现人员不能自行猜测的规则。

## 2. 权威来源与已知漂移

### 2.1 文档优先级

当主仓库 README、现有代码和 Wiki 设计不一致时，按以下顺序判断计划中的产品与实现范围：

1. 用户最新确认的决定；
2. [Product Requirements](Product-Requirements)；
3. [Feature Design](Feature-Design) 与各功能模块设计；
4. [Software Design](Software-Design) 和 [Data Model](Data-Model)；
5. [Routes and Pages](Routes-and-Pages)、[Design System](Design-System)；
6. [Testing and Acceptance Strategy](Testing-Strategy)、[Deployment](Deployment) 与 [Roadmap](Roadmap)；
7. 主仓库 README 与当前脚手架。

代码变更必须以当前仓库为实际编辑基础，但不能以脚手架或过期 README 扩展已经确认的产品范围。

### 2.2 README 已知不一致

主仓库 README 目前包含以下与已确认设计不一致或尚未实现的内容：

- Node.js 18+、npm 9+，而目标基线是 Node.js `24.12.0` 与 npm `11.6.2`；
- 收藏、偏好和 Zustand 持久化，而 MVP 明确不保存用户数据；
- 调色板生成、和谐色、图片／JSON／Tailwind 导出等后续功能，被描述为当前能力；
- 调色板与字体联合对比度、`@font-face` 导出等未确认范围；
- Cloudflare Pages 被描述为现行部署目标，而 MVP 唯一主生产环境是 GitHub Pages；
- `font:css`、测试和部署脚本被列为可用，但当前 `package.json` 中不存在；
- 项目结构、字体 manifest 和 Zustand 目录是旧设想，不是当前目标目录；
- README 徽章与技术版本描述没有反映当前仓库和 SDD 基线。

在 README 被单独校正前，不得把这些描述作为实现依据。

## 3. 当前仓库状态

### 3.1 已存在内容

当前主仓库包含：

- React、React DOM、TypeScript 与 Vite 的最小应用；
- ESLint 配置；
- Fontsource 的 IBM Plex Sans、Serif 和 Mono 依赖；
- `public/logo/` 下的品牌图形资源；
- 单一 `App.tsx` 和基础样式；
- `package-lock.json`；
- MIT 项目许可证。

当前页面仅渲染 `Chroma Type` 文本。路由、i18n、调色板数据、字体元数据、业务模块、测试配置和 GitHub Actions 尚未落地。

### 3.2 当前可用命令

| 命令 | 当前行为 |
| --- | --- |
| `npm ci` | 按现有 lockfile 安装依赖 |
| `npm run dev` | 启动 Vite 开发服务器 |
| `npm run build` | 执行 `tsc -b && vite build` |
| `npm run lint` | 执行 `eslint .` |
| `npm run preview` | 本地预览当前生产构建 |

运行不存在的脚本会失败。除 `npm run build:palettes` 已确认作为未来调色板编译入口外，i18n、字体校验、单元测试、E2E、axe、Lighthouse 和报告脚本的最终名称仍由 `DEPLOY-ISSUE-005` 跟踪。

### 3.3 当前配置与目标配置的差异

| 项目 | 当前仓库 | 目标设计 |
| --- | --- | --- |
| Node/npm 声明 | 未在 `package.json` 固定 | Node `24.12.x`、npm `11.6.2` |
| 直接依赖 | 多数使用 `^` 或 `~` | 精确版本，不使用浮动范围 |
| Vite base | 未配置 | `/chroma-type/` |
| 路由 | 未安装 | `react-router-dom@7.18.4` + `HashRouter` |
| i18n | 未安装 | `i18next@26.4.2` + `react-i18next@17.0.16` |
| 样式 | 手写模板 CSS | Tailwind CSS v4 + 语义 CSS Variables |
| 视觉 Token | 当前紫色强调色和模板排版 | Design System 的“中性工作室”Token 与 IBM Plex 界面字体 |
| 色彩计算 | 未安装 | `colorjs.io@0.7.1`，经适配器访问 |
| 字体资源 | Fontsource 包，并在入口导入 Sans／Serif 斜体 | 构建时打包的开放字体目录；IBM Plex Sans SC 为默认项，各 typeface 只含实际提供的 normal 常见字重 WOFF2 |
| 测试 | 未配置 | Vitest、Testing Library、Playwright、axe、Lighthouse CI |
| 部署 | 未配置 | GitHub Actions → GitHub Pages |

这些差异是 [Roadmap](Roadmap) 的 M1 工程基础工作，不应在文档中假装已经完成。

## 4. 本地环境与首次启动

### 4.1 目标环境

项目已确认以下可复现基线：

- Node.js `24.12.0`；
- npm `11.6.2`；
- npm lockfile；
- 直接依赖精确版本；
- CI 使用 `npm ci`。

当前 `package.json` 尚未声明 `engines.node` 和 `packageManager`。在 M1 完成前，开发者需要自行确认本地版本；不得使用忽略 engine 错误的参数作为长期方案。

```bash
node --version
npm --version
```

期望输出分别对应 `v24.12.0` 和 `11.6.2`。

### 4.2 获取和安装

```bash
git clone https://github.com/modan-photo/chroma-type.git
cd chroma-type
npm ci
```

使用 `npm ci` 保持与 lockfile 一致。只有在有意修改依赖并同步提交 `package.json` 与 `package-lock.json` 时才使用安装命令更新依赖。

### 4.3 启动开发服务器

```bash
npm run dev
```

使用终端显示的本地 URL 访问应用；不要依赖端口永远为 `5173`，因为端口占用时 Vite 可能选择其他端口。

### 4.4 当前提交前检查

在测试基础设施尚未实现时，当前最小检查为：

```bash
npm run lint
npm run build
```

这只是当前脚手架能够执行的检查，不等于满足 v0.1 发布门禁。

## 5. 目标目录结构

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

该结构表达最终模块边界，不要求在一次提交中创建空目录。目录应随对应能力和测试一起引入；P1/P2 功能不得为了“预留结构”提前成为可点击入口。

## 6. 架构与模块规则

### 6.1 调色板与字体域隔离

`palettes` 与 `typography` 是两个独立业务域：

- 不共享颜色、字体或排版业务状态；
- 不提供 Color × Type 组合；
- 不提供组合保存或联合导出；
- 只能共享应用壳、基础 UI、无障碍工具和不含业务状态的通用能力；
- 集成测试必须验证不存在跨域状态泄漏。

### 6.2 状态所有权

| 状态 | 所有者 | 生命周期 |
| --- | --- | --- |
| 当前路由 | Router | 当前标签页和浏览器历史 |
| 活动数据集／调色板 | 调色板路由 | 当前调色板流程 |
| 已加载批次与滚动位置 | 调色板列表 | 返回列表前 |
| 色值显示格式 | 调色板详情 | 当前详情 |
| 预览文本与排版参数 | 字体预览 | 当前页面会话 |
| 会话字体 | 字体预览 | 当前浏览器文档 |
| 字体观察模式 | 字体预览 | 当前页面会话 |

MVP 不使用 localStorage、IndexedDB、Cookie 或应用管理的持久缓存保存用户内容。不得引入跨域全局业务 Store 解决局部状态问题。

### 6.3 浏览器 API 适配器

Clipboard、File、FontFace、IntersectionObserver、ResizeObserver、Canvas 等浏览器能力应通过小型适配器或明确边界调用，以便测试成功、拒绝、不可用和清理路径。

适配器不能改变产品规则。例如 Clipboard 失败需要提供可选择文本，会话字体失败不能清除已有文本和参数。

### 6.4 色彩适配器

只有 `src/shared/color/adapter.ts` 可以导入 `colorjs.io/fn`。业务代码和 UI 不得依赖 Color.js 的对象或返回结构。

适配器负责隔离解析、转换、对比度、色域判断与 sRGB 映射；项目代码负责已经确认的显示精度、字符串格式化和 Alpha 限制。格式化后的数值不得再次作为连续颜色计算输入。

### 6.5 错误边界

- 构建时无效数据必须阻止生成可发布产物；
- 无效 URL、静态资源失败和浏览器权限拒绝使用局部可恢复状态；
- 单条调色板损坏不能使整个应用空白；
- manifest 或索引损坏属于数据集级错误；
- 不能用空白页面、仅控制台错误或不可恢复崩溃代替用户可理解的状态。

## 7. 路由、资源与 i18n

### 7.1 路由

MVP 仅包含：

| 路径 | 页面 |
| --- | --- |
| `#/` | 产品入口 |
| `#/palettes` | 数据集选择 |
| `#/palettes/:datasetId` | 当前数据集调色板 |
| `#/palettes/:datasetId/:paletteId` | 调色板详情 |
| `#/typography` | 字体目录 |
| `#/typography/:typefaceId` | 字体详情 |
| `#/about` | 产品与来源 |

未知 hash 和无效 ID 必须显示应用内本地化未找到状态。不得为 Color Tools、收藏、账号或其他延期功能增加可点击占位路由。

### 7.2 GitHub Pages 子路径

Vite 目标配置为：

```ts
base: '/chroma-type/'
```

源码不得使用绕过 base 的生产根路径引用。路由、字体、调色板 JSON、图标和翻译资源必须在 `/chroma-type/` 下通过生产构建验证。

### 7.3 i18n

- MVP 默认和回退语言均为 `zh-CN`；
- 资源按 `common`、`palettes`、`typography`、`about` 四个命名空间组织；
- 页面标题、导航、按钮、状态、错误和帮助文案通过翻译键管理；
- 字体名、许可证名和其他专有名称保留官方原文；
- 不启用语言自动检测、远程资源、`saveMissing` 或运行时翻译下载；
- 英文资源和语言切换属于后续版本。

## 8. 样式与组件开发

### 8.1 设计 Token

目标 Token 维护于 `src/styles/tokens.css`，使用：

- `--ui-*`：应用语义颜色；
- `--space-*`：4px 基础间距序列；
- `--radius-*`：圆角；
- Tailwind CSS v4 `@theme`：将设计 Token 映射为工具类。

调色板数据不得写入 `--ui-*`，P1 的 `--color-palette-*` 只属于导出文本，不参与应用主题。

### 8.2 响应式基线

- 移动端：`<768px`；
- 平板：`768～1023px`；
- 桌面：`≥1024px`；
- 页面最大内容宽度：1200px；
- 页面水平内边距：16px、24px、32px；
- 交互控件最小高度或点击区域：44px；
- 必须在 320px 与真实 200% 缩放下完成核心任务。

### 8.3 组件原则

- 优先使用原生语义元素；
- 自定义交互必须提供键盘等价操作、可见焦点和可感知状态；
- 复制、加载、错误和完成状态使用可见文本及适当 live region；
- 状态不能只靠颜色表达；
- 焦点使用 2px 实线环和 2px 外偏移；
- 非必要动画在 `prefers-reduced-motion: reduce` 下取消；
- 不为未实现功能创建伪按钮或不可用入口。

完整 Token 和组件状态以 [Design System](Design-System) 为准。

## 9. 调色板数据开发

### 9.1 不允许手动运行时编辑

MVP 调色板只能由项目源数据在构建阶段生成。应用运行时对象只读：

- 不提供颜色输入、编辑或创建；
- 不跨数据集混合、重组或联合导出；
- 用户选择一个数据集后只加载该来源；
- 复制和导出保留数据集归属；
- 不把构建时间写入运行时数据，以保证确定性。

### 9.2 数据目录

每个来源使用独立目录：

```text
data/palettes/<datasetId>/
├─ manifest.json
├─ palettes.json
└─ LICENSE*
```

实现 `npm run build:palettes` 时必须执行 Schema 与业务校验，至少覆盖 ID、归属、恰好四色、不透明颜色、许可证、来源和确定性输出。

### 9.3 生成产物

生成数据写入 `public/generated/palettes/`，应用先读取数据集索引，再加载活动 `datasetId` 的来源文件。不要手工修改生成文件；修复源数据或构建器后重新生成。

索引字段、文件名和拆分方式由 `DATA-ISSUE-001` 跟踪。在该事项关闭前不得自行固定不兼容契约。

### 9.4 首发内容阻塞项

`ISSUE-003` 仍需确定首发开放数据集、固定版本、48 组分配、编排和最终许可证审查。没有审查通过的来源、版本、许可证和归属信息，数据不得进入发布产物。

## 10. 字体资源开发

### 10.1 内置字体边界

MVP 打包经审查的开放授权 typeface 集合，IBM Plex Sans SC 为默认项，IBM Plex 既有四项资源是已验证基线而非完整目录。每个 typeface 至少包含一个 normal 静态 WOFF2，并在元数据中登记实际文件字重；预览统一设置 100～900 九个 CSS 预设值，浏览器可按字体匹配规则选择已加载字形或合成粗细。MVP 不纳入 Italic、Variable、TTF 或 OTF 内置资源；完整首发清单必须先关闭 `FONT-ISSUE-001`。

### 10.2 typeface 目录

```text
public/fonts/<typeface>/
├─ metadata.json
├─ checksums.sha256
├─ LICENSE.txt
└─ <one or more normal WOFF2 files at common weights>

public/generated/fonts/
└─ manifest.json
```

`metadata.json` 核心字段设计来源于 Google Fonts 字体目录的 `METADATA.pb` 模型，并转换为标准 JSON。`fonts` 和 `subsets` 必须使用 JSON 数组；可选 `family`、`type` 是 ChromaType 为卡片页脚增加的项目扩展。

元数据必须包含已确认的 `name`、`designer`、`license`、`category`、`date_added`、`fonts`、`subsets` 和 `source`。每个字体记录包含 `name`、`style`、`weight`、`filename`、`post_script_name`、`full_name` 和 `copyright`。

`public/generated/fonts/manifest.json` 是全部内置字体的运行时集合入口。它在构建阶段根据各 typeface 的 `metadata.json` 自动生成，包含结构版本、默认 typeface，以及各字体的稳定 ID、名称、元数据路径、许可证、分类、样式和字重摘要。不得手工编辑或维护第二份字体数组。

### 10.3 加入或更新内置字体

任何字体资源变更必须同时完成：

1. 从已批准的字体上游固定版本取得文件；
2. 核对来源仓库和完整提交 SHA；
3. 只保留批准的 normal WOFF2 和实际可用的常见字重；
4. 从上游文件与官方资料填写元数据，不从文件名猜测；
5. 保存与该字体元数据一致、未经修改的开放许可证原文；
6. 更新独立的 `checksums.sha256`；
7. 校验文件白名单、字节数、摘要、元数据和许可证；
8. 重新生成并校验 `public/generated/fonts/manifest.json`；
9. 验证清单摘要与单项元数据一致、默认项存在、顺序稳定且路径兼容 Vite base；
10. 验证首页与调色板页面没有加载字体预览专用文件；
11. 验证字体目录以预设 400 渲染可见卡片，详情固定显示九个预设字重且只加载当前 typeface 匹配到的资源，不预取完整目录。

完整固定版本、提交、文件大小和 SHA-256 以 [Software Design](Software-Design) 为准。

### 10.4 用户字体

- 只响应用户主动选择的一个 `.woff2`、`.woff`、`.ttf` 或 `.otf` 文件；
- 单文件不得超过 20 MiB；
- 只在当前浏览器文档内读取和预览；
- 不上传，不写入 localStorage、IndexedDB 或持久缓存；
- 只有 `FontFace.load()` 成功后才应用；
- 失败不清除文本、参数或此前有效字体；
- 替换、离开或卸载时删除旧 `FontFace` 并释放引用；
- 不把文件名、字体内容或预览文字写入遥测。

## 11. 依赖管理

### 11.1 固定版本

目标 `package.json` 中的直接依赖不使用 `^`、`~`、`latest` 或其他浮动范围。新增或升级直接依赖时：

1. 先确认其属于已批准技术栈或完成设计评审；
2. 使用精确版本；
3. 同时提交 `package.json` 与 `package-lock.json`；
4. 检查 Node `24.12.0` 的兼容性；
5. 执行完整质量门禁；
6. 将依赖升级作为可识别的独立变更。

### 11.2 已确认目标依赖

关键目标版本包括：

| 能力 | 包与版本 |
| --- | --- |
| 路由 | `react-router-dom@7.18.4` |
| i18n | `i18next@26.4.2`、`react-i18next@17.0.16` |
| 样式 | `tailwindcss@4.3.3`、`@tailwindcss/vite@4.3.3` |
| 色彩 | `colorjs.io@0.7.1` |
| 单元测试 | `vitest@5.0.3` |
| DOM 环境 | `jsdom@29.1.1` |
| 组件测试 | Testing Library 已确认固定版本集合 |
| 浏览器测试 | `@playwright/test@1.63.0` |
| 无障碍 | `@axe-core/playwright@4.13.0` |
| 性能 | `@lhci/cli@0.15.1` |

完整兼容矩阵以 SDD 第 3.2.1 节为准。不要以“最新版本”替换已经确认的版本。

### 11.3 不应引入的依赖或服务

MVP 不需要：

- 业务后端、数据库或账号系统；
- Zustand 或其他跨域持久 Store；
- 远程字体服务；
- 远程翻译后端或语言检测器；
- 产品分析、统计 Cookie、用户／设备标识；
- 第三方错误、trace、axe 或 Lighthouse 报告上传服务；
- Cloudflare Pages 生产部署依赖。

## 12. 测试驱动的实现要求

### 12.1 可测试性

以下能力应实现为无 UI 依赖的纯函数：

- 色值解析、转换和格式化；
- 对比度与 AA/AAA 判断；
- OKLCH 派生与分类；
- 调色板排序与序列化；
- 排版参数钳制；
- Schema 与业务规则校验。

浏览器 API 通过适配器隔离，组件测试验证用户可见行为，Playwright 验证真实浏览器闭环。不要通过暴露组件内部实现细节来换取测试便利。

### 12.2 目标提交前门禁

当 M1 与 M6 落地后，提交和发布检查应依次覆盖：

1. `npm ci`；
2. lint 与类型检查；
3. i18n 完整性；
4. 调色板编译、字体校验与全局字体 manifest 生成；
5. 单元、Schema、组件和路由测试；
6. Vite 生产构建；
7. Playwright 浏览器测试；
8. axe 自动无障碍检查；
9. Lighthouse 与资源预算；
10. 人工候选版本检查；
11. GitHub Pages 生产冒烟。

最终 npm 脚本名尚未确认，因此本文不提供不可执行的组合命令。详细矩阵见 [Testing and Acceptance Strategy](Testing-Strategy)。

### 12.3 失败处理

- 不删除或放宽失败断言来适配缺陷；
- 不用大范围 axe `exclude()` 绕过违规；
- 不仅更新视觉快照而不审查差异来源；
- 不把失败构建上传为 Pages artifact；
- 不用手工修改生成产物修复构建错误；
- 不使用真实用户字体或内容作为测试夹具。

## 13. 日常开发流程

### 13.1 开始工作

1. 确认需求编号、目标里程碑和对应设计文档；
2. 检查工作区状态，避免覆盖他人未提交改动；
3. 确认本地 Node/npm 版本；
4. 使用 `npm ci` 恢复 lockfile 环境；
5. 只实现当前需求范围，不顺带启用延期功能。

分支命名、Pull Request 模板和非 `main` 分支 CI 策略尚未形成项目决定；其中 CI 策略由 `DEPLOY-ISSUE-001` 跟踪。

### 13.2 实现过程中

- 让代码边界与 `src/app`、`features`、`shared`、`i18n` 分层一致；
- 新增用户可见文案时同步更新 `zh-CN` 翻译键；
- 新增状态时确认所有者、生命周期、URL 表达和持久化边界；
- 新增浏览器 API 时提供失败与清理路径；
- 修改颜色、数据或字体契约时同步 Schema、夹具和测试；
- 修改页面或路由时同步 Routes and Pages；
- 修改范围、验收或版本承诺时同步 PRD、模块文档和 Roadmap。

### 13.3 提交前

当前至少执行：

```bash
npm run lint
npm run build
```

并检查：

- `git diff` 只包含预期文件；
- 没有提交 `node_modules/`、`dist/`、日志或本地文件；
- 没有把用户字体、私密配置或测试报告加入仓库；
- lockfile 与依赖变更一致；
- 生成文件来自构建过程；
- 相关 Wiki 仍与实现一致。

测试基础设施落地后，以完整测试策略替换上述最小命令集合。

### 13.4 完成定义

功能不能仅以“页面看起来可用”视为完成。至少需要：

- 可追踪到正式需求或已确认事项；
- 满足模块边界与数据生命周期；
- 覆盖正常、错误、空数据和浏览器能力拒绝路径中已有明确设计的部分；
- 具有相应层级的自动化测试；
- 通过键盘、响应式、i18n 和无障碍约束；
- 不引入未授权持久化、上传或跨域状态；
- 更新受影响的设计与使用文档；
- 满足当前里程碑完成条件。

## 14. 安全、隐私与许可证

### 14.1 客户端与凭据

- 静态客户端不得包含 GitHub token、私密配置或业务密钥；
- 浏览器环境变量不能用来保存秘密；
- GitHub Actions 默认只读仓库，部署阶段才获得 Pages 写入与 OIDC 权限；
- 不为静态部署申请 Issues、Pull Requests、Packages 或仓库写入等无关权限。

### 14.2 用户数据

- 不采集预览文本、字体文件、导入内容或用户创作数据；
- 不生成用户或设备标识；
- 不设置产品分析 Cookie；
- 不接入分析 SDK；
- 会话状态在页面离开或刷新后不承诺恢复。

### 14.3 第三方内容

- 每个调色板数据集保持独立来源、固定版本、许可证与归属；
- 每个内置字体保存来源提交、许可证、元数据和校验和；
- 不用项目 MIT License 替代字体或数据的独立许可证；
- 许可证不明确的内容不得进入生产构建。

## 15. 常见问题

### 可以直接编辑 `public/generated/palettes/` 吗？

不可以。它是构建产物。应修改来源数据、Schema 或构建器，然后运行 `npm run build:palettes`。

### 可以为了调试把颜色输入框放进 MVP 吗？

不能进入用户可见产品路径。MVP 调色板必须由构建生成且运行时只读。

### 可以把本地字体保存到浏览器吗？

不可以。用户字体仅在当前浏览器文档内有效，不上传、不进入持久存储。

### 可以直接在组件里调用 Color.js 吗？

不可以。统一通过 `src/shared/color/adapter.ts`。

### 可以现在实现 Color Tools 页面吗？

不可以作为 v0.1 工作。Color Tools 已完成规划草案但功能延期，启用前还需要关闭相应 `CLR-ISSUE-*`。

### 可以使用 README 中的收藏、Zustand 或 Cloudflare 方案吗？

不可以。它们与当前 MVP 设计冲突或尚未获准。README 需要后续校正。

### 为什么文档没有给出统一的 `npm test` 命令？

因为最终脚本名尚未确认，`DEPLOY-ISSUE-005` 仍待处理。在脚本真实加入 `package.json` 后再更新本文。

## 16. 待处理事项

| 事项 | 开发影响 |
| --- | --- |
| `ISSUE-003` | 首发调色板内容、许可和固定测试夹具 |
| `PAL-ISSUE-001` | 整组复制序列化与测试 |
| `DATA-ISSUE-001` | 调色板生成索引和运行时仓储契约 |
| `FONT-ISSUE-001` | 完整首发内置字体清单及逐项来源、许可、字重、文件白名单、字节数、SHA-256 和总量 |
| `FONT-ISSUE-002` | 字体详情九个预设字重渲染所需资源的渐进加载预算 |
| `DEPLOY-ISSUE-001` | 分支与 Pull Request 检查策略 |
| `DEPLOY-ISSUE-004` | GitHub Actions action 固定引用策略 |
| `DEPLOY-ISSUE-005` | 本地与 CI 的最终 npm 命令名 |
| `TEST-ISSUE-001` | 测试目录、命名、夹具和视觉基线路径 |
| README 对齐 | 移除过期功能、环境、目录、脚本和部署描述 |

这些事项未关闭时，开发者应继续实现不受其阻塞的工作，不得自行固定会造成不兼容的数据或发布契约。

## 17. 参考资料

| 文档 | 用途 |
| --- | --- |
| [Product Requirements](Product-Requirements) | 产品范围、需求编号和 MVP 验收 |
| [Feature Design](Feature-Design) | 功能流程、参数与延期范围 |
| [Software Design](Software-Design) | 架构、技术栈、数据和实现约束 |
| [Information Architecture](Information-Architecture) | 内容组织与模块边界 |
| [Routes and Pages](Routes-and-Pages) | Hash 路由与页面契约 |
| [Design System](Design-System) | Token、组件、响应式和交互规范 |
| [Palette Module](Palette-Module) | 调色板实现细节 |
| [Typography Preview Module](Typography-Preview-Module) | 字体预览实现细节 |
| [Data Model](Data-Model) | Schema、状态与生命周期 |
| [Deployment](Deployment) | 构建、CI/CD 与 GitHub Pages |
| [Testing and Acceptance Strategy](Testing-Strategy) | 测试层级、门禁与发布验收 |
| [Roadmap](Roadmap) | 实施顺序和里程碑完成条件 |
| [Color Tools Module](Color-Tools-Module) | 后续高级色彩工具边界 |
