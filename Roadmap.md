# Roadmap — ChromaType

| 字段 | 内容 |
| --- | --- |
| 版本 | 0.1 |
| 状态 | Draft |
| 日期 | 2026-10-07 |
| 规划方式 | 按依赖与发布门禁排序，不承诺日历日期 |
| 产品需求 | [Product Requirements](Product-Requirements) |
| 功能设计 | [Feature Design](Feature-Design) |
| 软件设计 | [Software Design](Software-Design) |
| 目标 | v0.1 MVP → v0.2 → v0.3 → v1.0 |

## 1. 路线图说明

本文把 ChromaType 已确认的产品范围转换为实施顺序、阶段产物和完成条件。路线图描述“先完成什么、依赖什么、达到什么标准”，不提供未经评估的日期、工时或人员承诺。

当前 Wiki 已形成需求与设计基线，但主仓库仍接近 React + TypeScript + Vite 初始脚手架。除基础开发、构建和 lint 命令外，路由、i18n、数据编译、业务模块、测试和 GitHub Pages workflow 尚未实现。因此本文中的“设计完成”不代表代码已经交付。

## 2. 状态定义

| 状态 | 含义 |
| --- | --- |
| 已确认 | 范围或设计决策已经记录，可作为实现依据 |
| 设计完成 | 对应 Wiki 文档已经形成初稿并通过内部一致性检查 |
| 待确认 | 缺少实现所需的明确决策 |
| 未开始 | 主仓库中尚未实现或未验证 |
| 进行中 | 已开始但尚未达到阶段完成条件 |
| 已完成 | 代码、测试、文档和验收均满足该项完成条件 |
| 延后 | 不属于当前版本，不得以空入口进入发布 |

阶段状态应以仓库代码、自动化结果和验收证据为准，不以文档存在作为实现完成依据。

## 3. 当前基线

### 3.1 文档基线

| 文档 | 状态 | 作用 |
| --- | --- | --- |
| [Product Requirements](Product-Requirements) | 设计完成 | 产品范围、优先级与发布验收 |
| [Feature Design](Feature-Design) | 设计完成 | 功能规则、参数与业务流程 |
| [Software Design](Software-Design) | 设计完成 | 架构、技术选型、数据、测试与性能 |
| [Information Architecture](Information-Architecture) | 设计完成 | 内容结构与模块边界 |
| [Routes and Pages](Routes-and-Pages) | 设计完成 | Hash 路由与页面状态 |
| [Design System](Design-System) | 设计完成 | 视觉 Token、组件与响应式规则 |
| [Palette Module](Palette-Module) | 设计完成 | 调色板模块详细设计 |
| [Typography Preview Module](Typography-Preview-Module) | 设计完成 | 字体模块详细设计 |
| [Data Model](Data-Model) | 设计完成 | 数据对象、生命周期与校验 |
| [Deployment](Deployment) | 设计完成 | GitHub Pages 与发布门禁 |
| [Testing and Acceptance Strategy](Testing-Strategy) | 设计完成 | 测试层级、质量门禁与发布验收 |
| [Development Guide](Development-Guide) | 设计完成 | 本地开发、实现约束与提交前检查 |
| [FAQ](FAQ) | 设计完成 | 用户与维护者常见问题 |
| [Color Tools Module](Color-Tools-Module) | 规划完成、功能延后 | P1/P2 高级色彩工具设计 |

### 3.2 主仓库基线

| 能力 | 当前状态 |
| --- | --- |
| React + TypeScript + Vite 脚手架 | 已存在 |
| 基础 `dev`、`build`、`lint`、`preview` | 已存在 |
| 精确依赖与 Node/npm 声明 | 未开始 |
| Tailwind CSS v4 与 Design System Token | 未开始 |
| HashRouter 六个页面 | 未开始 |
| i18n 与简体中文资源 | 未开始 |
| 调色板构建与运行时数据 | 未开始 |
| 调色板模块 | 未开始 |
| 字体预览模块 | 未开始 |
| 自动化测试与性能门禁 | 未开始 |
| GitHub Pages workflow | 未开始 |

### 3.3 当前原则

- 先完成 P0 核心闭环，再启用 P1/P2 功能；
- 调色板与字体预览保持业务状态和视觉 Token 隔离；
- 调色板只能由项目构建生成，运行时不提供颜色输入或编辑；
- 用户字体只在当前浏览器会话使用，不上传、不持久化；
- 不创建收藏、账号、同步或产品分析能力；
- 不用“即将推出”的可点击入口代替尚未实现的功能。

## 4. 实施总览

```mermaid
flowchart LR
    M0[M0 设计与决策基线] --> M1[M1 工程基础]
    M1 --> M2[M2 数据与内容管线]
    M1 --> M3[M3 应用壳与共享 UI]
    M2 --> M4[M4 调色板核心闭环]
    M2 --> M5[M5 字体预览核心闭环]
    M3 --> M4
    M3 --> M5
    M4 --> M6[M6 集成与质量门禁]
    M5 --> M6
    M6 --> M7[M7 v0.1 生产发布]
    M7 --> V02[v0.2 效率与交付]
    V02 --> V03[v0.3 创作扩展]
    V03 --> V10[v1.0 稳定发布]
```

M2 与 M3 可在 M1 基础上并行推进；M4 与 M5 在共享基础稳定后可以独立实现，但必须在 M6 合并验证模块隔离与共同发布门禁。

## 5. M0 — 设计与决策基线

### 5.1 目标

把阻塞 MVP 实现的内容和数据契约确定到可以编写 Schema、测试夹具和构建脚本的程度。

### 5.2 已完成

- PRD、功能设计和 SDD 已建立；
- 信息架构、页面、设计系统和两个核心模块已下钻；
- 数据模型和 GitHub Pages 部署设计已建立；
- IBM Plex 字体、字重、版本、来源提交、文件大小和 SHA-256 已固定；
- Color.js、Tailwind CSS v4、i18n、测试工具链与性能预算已确认；
- 六个 HashRouter 页面和 MVP 模块边界已确认。

### 5.3 MVP 实现前必须关闭

| 事项 | 必须产物 | 阻塞范围 |
| --- | --- | --- |
| `ISSUE-003` | 首发开放数据集清单、固定版本、48 组分配、编排和许可证审查 | 调色板内容、测试夹具、发布 |
| `PAL-ISSUE-001` | 整组复制固定分隔符和输出样例 | 复制序列化与测试 |
| `DATA-ISSUE-001` | 数据集索引字段、文件名和来源产物拆分契约 | 构建器与运行时仓储 |
| `DEPLOY-ISSUE-004` | GitHub Actions action 固定引用策略 | workflow 供应链 |
| `DEPLOY-ISSUE-005` | 校验、测试和报告的 npm 命令名 | 本地与 CI 复现 |

### 5.4 可延后确认

| 事项 | 最迟确认阶段 |
| --- | --- |
| `DATA-ISSUE-002` P1 色相分类枚举 | v0.2 搜索／筛选实现前 |
| `DATA-ISSUE-003` Schema 版本迁移策略 | v1.0 稳定格式前 |
| `DATA-ISSUE-004` 标签原文与归一化双表示 | v0.2 标签筛选前 |
| `DEPLOY-ISSUE-001` PR 与非 main 检查策略 | 团队启用合并门禁前 |
| `DEPLOY-ISSUE-002` CI artifact 保留期限 | 首次正式 workflow 启用前 |
| `DEPLOY-ISSUE-003` 部署后冒烟失败恢复流程 | v0.1 生产发布前 |

### 5.5 完成条件

- 所有 MVP 阻塞项具有明确决策和可测试样例；
- 决策同步到 PRD、功能设计、SDD 和对应模块文档；
- 没有互相冲突的字段、格式或发布规则；
- 实现人员无需猜测首发数据、序列化或构建入口。

## 6. M1 — 工程基础

### 6.1 目标

把初始脚手架调整为可复现、可路由、可国际化、可测试的应用基础。

### 6.2 工作项

| 工作项 | 设计依据 | 状态 |
| --- | --- | --- |
| 固定 Node.js `24.12.x` 与 npm `11.6.2` | SDD `ISSUE-008` | 未开始 |
| 将直接依赖改为精确版本并更新 lockfile | SDD `DD-014` | 未开始 |
| 安装固定版本的路由、i18n、Tailwind、Color.js 和测试依赖 | Software Design | 未开始 |
| 配置 Tailwind CSS v4 CSS-first 与语义 Token | Design System | 未开始 |
| 配置 Vite `base: '/chroma-type/'` | Deployment | 未开始 |
| 建立 HashRouter 与六个页面骨架 | Routes and Pages | 未开始 |
| 建立 `zh-CN` 四个命名空间与缺失键门禁 | Feature Design | 未开始 |
| 建立共享浏览器 API 适配器与错误边界 | Software Design | 未开始 |
| 建立 Vitest、Testing Library 和基础测试配置 | Software Design | 未开始 |

### 6.3 完成条件

- `npm ci` 在固定 Node/npm 环境成功；
- lint、类型检查和基础测试成功；
- 六个路由及未找到页面可加载；
- `/chroma-type/` base 下资源路径正确；
- 简体中文页面不出现空白翻译键；
- 应用壳在 320px、200% 缩放和键盘导航下可操作；
- 尚未实现的功能不显示伪交互入口。

## 7. M2 — 数据与内容管线

### 7.1 目标

生成经过许可、Schema 和业务规则校验的调色板与字体静态资源。

### 7.2 调色板管线

- 关闭 `ISSUE-003` 和 `DATA-ISSUE-001`；
- 建立 `data/palettes/<datasetId>/` 和 `schemas/`；
- 实现 `DatasetManifest`、`PaletteSourceRecord` 和 `GeneratedPalette` Schema；
- 实现 `npm run build:palettes`；
- 完成 ID、归属、四色、不透明颜色、许可证和归属校验；
- 通过 Color.js 适配器规范化 HEX、生成 OKLCH 派生值和标签；
- 输出数据集索引、来源隔离 JSON、终端摘要和 JSON 报告；
- 验证相同输入产生相同运行时数据；
- 建立 48 组首发内容和固定自动化夹具。

### 7.3 字体资源管线

- 按 SDD 从 IBM Plex 官方发布包纳入四个 typeface；
- 每个 typeface 保存 normal 400、500、600、700 的 WOFF2；
- 建立符合 Google Fonts 元数据模型来源的 `metadata.json`；
- 保存 SIL OFL 1.1 原文和独立 `checksums.sha256`；
- 校验固定来源提交、文件白名单、字节数和 SHA-256；
- 从全部已校验的单项元数据确定性生成 `public/generated/fonts/manifest.json`，固定默认项和显示顺序；
- 确保首页和调色板页面不预加载字体预览专用资源。

### 7.4 完成条件

- 非法调色板、跨来源引用、重复 ID 或缺失许可证会使构建失败；
- 字体元数据、来源、许可证或摘要不匹配会使构建失败；
- 全局字体 manifest 与单项元数据一致，路径有效且相同输入产生字节级一致结果；
- 运行时产物按来源隔离且可由静态服务器读取；
- 构建报告可定位来源、位置、问题和严重级别；
- 发布内容与审核通过的来源清单一致。

## 8. M3 — 应用壳与共享 UI

### 8.1 目标

实现两个业务模块共享、但不保存业务状态的应用基础和设计系统组件。

### 8.2 工作项

- 产品导航、页头、内容容器和未找到状态；
- Button、IconButton、Input、Textarea、Select、Range、Segmented Control；
- Card、Panel、Disclosure、Dialog、Status、Live Region、Code Block；
- 浅色／深色系统主题与语义 Token；
- 4px 间距序列、三档断点和触控目标；
- 标题、表单、错误、加载和焦点契约；
- `prefers-reduced-motion` 支持；
- 路由切换焦点与浏览器历史行为；
- 产品与来源信息页面的结构和许可证入口。

### 8.3 完成条件

- 共享组件具有默认、hover、focus、active、disabled、loading 和 error 等适用状态；
- 状态不只依赖颜色；
- 应用主题不读取调色板或字体观察模式；
- 控件标签、帮助和错误可被辅助技术关联；
- 320px、768px、1440px 基线没有页面级横向溢出；
- 共享组件通过键盘和自动 axe 基础检查。

## 9. M4 — 调色板核心闭环

### 9.1 目标

让用户无需登录即可从单一来源中浏览、查看、检查并复制一个只读四色调色板。

### 9.2 工作项

| 能力 | 需求 | 状态 |
| --- | --- | --- |
| 数据集选择与来源摘要 | `PR-PAL-001` | 未开始 |
| 当前数据集首批／后续 24 项 | `PR-PAL-001` | 未开始 |
| 无限滚动与“加载更多”后备入口 | `PR-PAL-001` | 未开始 |
| 列表返回批次、滚动与焦点恢复 | `PR-PAL-001` | 未开始 |
| 单色与整组复制 | `PR-PAL-002` | 未开始 |
| 调色板详情和归属 | `PR-PAL-003` | 未开始 |
| HEX／RGB／HSL／OKLCH | `PR-PAL-004` | 未开始 |
| 六个颜色对与 AA／AAA | `PR-A11Y-001` | 未开始 |
| CSS Variables | `PR-EXP-001` | 未开始 |
| 键盘、语义、缩放和状态反馈 | `PR-A11Y-003` | 未开始 |

### 9.3 明确不做

- 跨数据集混合列表；
- 颜色输入、创建、编辑、删除或重排；
- 收藏、历史或最近使用；
- 把调色板发送到字体模块；
- P1 搜索、筛选、建议和扩展导出入口。

### 9.4 完成条件

- 任一可见调色板都属于 URL 中的数据集；
- 错误、空数据、损坏记录和后续批次失败均有恢复路径；
- 格式与复制顺序满足固定测试样例；
- Clipboard 拒绝时提供可选择文本；
- 对比度只做颜色对声明，不宣称整个调色板合规；
- 仅键盘可完成选择、浏览、详情、复制和返回流程。

## 10. M5 — 字体预览核心闭环

### 10.1 目标

让用户使用内置 IBM Plex 或单个本地字体完成文本与八层级排版预览。

### 10.2 工作项

| 能力 | 需求 | 状态 |
| --- | --- | --- |
| 中文、English、中英混排预设 | `PR-TYP-001`、`PR-I18N-001` | 未开始 |
| 纯文本编辑与即时预览 | `PR-TYP-001` | 未开始 |
| 四个内置 IBM Plex typeface | `PR-TYP-002` | 未开始 |
| 会话字体格式、20 MiB、单文件限制 | `PR-TYP-002` | 未开始 |
| FontFace 加载、替换、失败回退和清理 | `PR-TYP-002` | 未开始 |
| 字号、字重、行高和字间距 | `PR-TYP-003` | 未开始 |
| H1～H6、Body、Caption | `PR-TYP-004` | 未开始 |
| 当前层级／全部层级恢复 | `PR-TYP-003` | 未开始 |
| 浅色／深色观察模式 | `PR-TYP-006` | 未开始 |
| 键盘、语义、缩放和加载状态 | `PR-A11Y-003` | 未开始 |

### 10.3 明确不做

- 远程字体服务；
- 用户字体上传或持久化；
- Italic、Variable 或多文件用户字族；
- 用户编辑观察模式颜色；
- 调色板颜色联动；
- MVP 字体图片导出。

### 10.4 完成条件

- 默认中文、IBM Plex Sans SC、八层级和浅色观察模式正确；
- 目标字体成功加载后才声明正在使用；
- 本地字体失败不清空文本、参数或此前有效字体；
- 替换、离开或刷新时会话字体得到释放；
- 参数范围、步长、钳制和恢复通过测试；
- 长文本、移动布局和 200% 缩放不裁切核心内容；
- 字体页面不读取调色板状态或颜色。

## 11. M6 — 集成与质量门禁

### 11.1 目标

把两个独立模块、共享 UI、构建数据和生产配置整合为可发布候选版本。

### 11.2 自动化门禁

- lint、类型检查、i18n 校验和调色板编译；
- Vitest 单元、Schema 和构建确定性测试；
- Testing Library 组件测试；
- 六个路由和无效 ID 测试；
- Playwright Chromium、Firefox、WebKit、移动和 320px 项目；
- `@axe-core/playwright` WCAG 2.2 A/AA 可检测规则；
- Lighthouse CI 五个代表性路由、五次采样和资源预算；
- 生产构建静态服务器上的 base、资源与 hash 刷新验证。

### 11.3 性能门禁

| 指标 | v0.1 预算 |
| --- | ---: |
| LCP | ≤ 2.5s |
| INP | ≤ 200ms |
| CLS | ≤ 0.1 |
| TBT | ≤ 200ms |
| 单个主线程长任务 | ≤ 50ms |
| 格式切换／参数更新到画面 | ≤ 100ms |
| 首屏 JavaScript | gzip 后 ≤ 200 KiB |
| 首屏 CSS | gzip 后 ≤ 50 KiB |
| 关键资源合计 | gzip 后 ≤ 300 KiB |
| 当前数据集首次响应 | gzip 后 ≤ 100 KiB |
| 单个 IBM Plex Sans SC 预览就绪 | Slow 4G 下 ≤ 25s |

### 11.4 人工门禁

- Chrome 与 Firefox 真实 200% 缩放；
- 仅键盘完成两条核心流程；
- Windows Chrome + NVDA 冒烟；
- 系统浅色／深色主题；
- 字体浅色／深色观察模式；
- `prefers-reduced-motion`；
- 真实 Clipboard 和本地字体；
- 当前稳定版及前一主版本浏览器检查；
- 第三方数据和字体许可证复核。

### 11.5 完成条件

- 自动化门禁全部通过；
- axe A/AA 违规为零，`incomplete` 已人工复核；
- 人工发现的 P0／阻断缺陷为零；
- 构建报告包含 JavaScript、CSS、JSON 和字体体积；
- 失败报告、截图和 trace 可用于本地诊断；
- 模块之间不存在状态泄漏或联合结果。

## 12. M7 — v0.1 生产发布

### 12.1 目标

通过 GitHub Actions 将同一次通过门禁的 `dist/` 发布到 GitHub Pages，并验证生产核心流程。

### 12.2 工作项

- 关闭 `DEPLOY-ISSUE-003`、`DEPLOY-ISSUE-004` 和 `DEPLOY-ISSUE-005`；
- 建立 `.github/workflows/deploy.yml`；
- 触发范围限定为 `main` 更新和手动执行；
- 使用内容只读、Pages 写入和 OIDC 部署最小权限；
- 按完整门禁生成唯一 `dist/` Pages artifact；
- 部署失败时保留上一成功版本；
- 执行 `/chroma-type/`、静态资源、HashRouter、调色板与字体生产冒烟；
- 记录发布 Git 提交、workflow run 和验收结果。

### 12.3 v0.1 发布定义

v0.1 只有同时满足以下条件才算完成：

1. 调色板选择、列表、详情、格式、复制、对比度和 CSS Variables 可用；
2. 字体文本、内置／会话字体、参数、八层级和观察模式可用；
3. 简体中文覆盖全部页面和状态；
4. 调色板与字体模块无业务状态传递；
5. 320px、200% 缩放和键盘核心流程可用；
6. 构建、静态部署和生产冒烟通过；
7. 不存在已知 P0 或阻断缺陷；
8. 数据集、字体、许可证和归属均可追溯。

## 13. v0.2 — 效率与交付

v0.2 的目标是提升已存在工作流的发现和交付效率，不改变两个核心模块的隔离原则。

| 能力 | 来源需求 | 前置条件 |
| --- | --- | --- |
| 数据集内搜索、筛选和排序 | `PR-PAL-005` | 关闭 `DATA-ISSUE-002`、`DATA-ISSUE-004` |
| 同一调色板内高对比度组合建议 | `PR-A11Y-002` | 确认选择与并列排序规则 |
| JSON 导出 | `PR-EXP-002` | 固定 `PaletteExportV1` 与版本策略 |
| Tailwind CSS v4 片段 | `PR-EXP-002` | 保持顶层 `@theme` 已确认格式 |
| 调色板／字体 PNG | `PR-EXP-003` | 完成 Canvas、长文本与资源释放测试 |
| 完整英文界面与语言切换 | `PR-I18N-002` | `en` 与 `zh-CN` 键集合一致 |
| 手动主题设置 | PRD v0.2 规划 | 交互、持久化边界和设计 Token `TBD` |
| 色值转换器与渐变 | `PR-CLR-001`、`PR-CLR-002` | 先生成并确认 Color Tools Module |
| 性能和无障碍专项优化 | PRD v0.2 规划 | 基于 v0.1 实验室与人工结果 |

v0.2 不增加跨数据集组合、调色板到字体传递、收藏或用户数据存储。

## 14. v0.3 — 创作扩展

| 能力 | 来源需求 | 设计状态 |
| --- | --- | --- |
| 本地图片取色 | `PR-CLR-004` | 延后；算法、输入和结果规则 `TBD` |
| OKLCH 和谐色生成 | `PR-CLR-003` | 延后；算法与数量 `TBD` |
| 字体预览预设增强 | PRD v0.3 规划 | 名称、参数和交互 `TBD` |
| 色盲模拟 | `PR-CLR-005` | 延后；模拟类型与局限说明 `TBD` |

进入实现前必须生成或更新 Color Tools Module，确认输入、算法、隐私、结果、无障碍和测试边界。图片继续在浏览器本地处理，不能因扩展能力引入默认上传。

## 15. v1.0 — 稳定发布

### 15.1 目标

在核心工作流稳定后，明确兼容承诺并完成发布、文档和合规闭环。

### 15.2 进入条件

- 关闭 `DATA-ISSUE-003` 并定义 Schema 兼容与迁移策略；
- 稳定调色板运行时和导出格式；
- 完整自动化构建、测试和生产恢复流程；
- 完成性能、浏览器兼容性与 WCAG 2.2 AA 审计；
- 文档、FAQ、隐私说明和第三方许可证完整；
- 发布流程具有可验证的上一成功版本恢复方法；
- 版本范围内不存在已知 P0 或阻断缺陷。

## 16. 文档路线

| 顺序 | 文档 | 目的 | 状态 |
| ---: | --- | --- | --- |
| 1 | PRD、Feature Design、SDD | 需求与总体设计基线 | 已完成初稿 |
| 2 | IA、Routes and Pages、Design System | 页面与视觉基线 | 已完成初稿 |
| 3 | Palette Module | 调色板详细设计 | 已完成初稿 |
| 4 | Typography Preview Module | 字体详细设计 | 已完成初稿 |
| 5 | Data Model | 数据与生命周期 | 已完成初稿 |
| 6 | Deployment | 发布和门禁 | 已完成初稿 |
| 7 | Roadmap | 实施顺序和版本规划 | 本文 |
| 8 | FAQ | 产品边界、隐私、许可和使用说明 | 已完成初稿 |
| 9 | Color Tools Module | P1/P2 高级色彩工具 | 已完成规划草案，功能延期 |
| 10 | Testing and Acceptance Strategy | 测试层级、质量门禁与发布验收 | 已完成初稿 |
| 11 | Development Guide | 本地开发、实现约束与提交前检查 | 已完成初稿 |

## 17. 风险与控制

| 风险 | 影响 | 控制措施 |
| --- | --- | --- |
| 首发数据集授权或编排未完成 | 调色板和发布被阻塞 | 优先关闭 `ISSUE-003`，许可缺失阻止构建 |
| MVP 范围继续扩张 | 核心闭环延期 | 只实现 P0；P1/P2 不显示空入口 |
| 色彩转换精度不一致 | 视觉与复制结果偏差 | 统一 Color.js 适配器、精度规则和回归样例 |
| 在线或大体积字体加载慢 | 页面阻塞和布局变化 | 自托管、按需加载、系统回退、独立 25 秒预算 |
| 静态托管子路径错误 | 资源 404 或页面不可用 | 固定 Vite base、HashRouter 和生产冒烟 |
| WCAG 结果被理解为整体合规 | 用户形成错误判断 | 只表达颜色对结果，保留人工审计 |
| 自动化通过被当作完整无障碍证明 | 阻断问题进入生产 | axe + 键盘 + 200% 缩放 + NVDA 人工门禁 |
| 用户字体或文本被持久化 | 隐私边界被破坏 | 会话内存处理、无分析 SDK、卸载时清理 |
| 发布后冒烟失败无恢复手册 | 生产恢复延迟 | v0.1 前关闭 `DEPLOY-ISSUE-003` |

## 18. 版本范围总表

| 能力 | v0.1 | v0.2 | v0.3 | v1.0 |
| --- | --- | --- | --- | --- |
| 来源隔离调色板 | 核心浏览与详情 | 搜索、筛选、排序 | 内容扩展按评审 | 稳定格式 |
| 复制与导出 | 单色、整组、CSS Variables | JSON、Tailwind、PNG | 更多格式按反馈 | 兼容承诺 |
| 对比度 | 六个颜色对 AA／AAA | 组合建议 | 色盲模拟 | 完整审计 |
| 字体预览 | IBM Plex、会话字体、八层级 | PNG、英文界面 | 预设增强 | 稳定体验 |
| 色彩工具 | 不提供入口 | 转换器、渐变 | 取色、和谐色、模拟 | 按稳定范围整合 |
| 国际化 | 完整简体中文 | 英文与语言切换 | 更多语言按反馈 | 键集合稳定 |
| 用户数据 | 不持久化 | 不默认扩展 | 另行评审 | 以正式隐私设计为准 |
| 部署 | GitHub Pages 自动发布 | 门禁优化 | 按需扩展 | 完整恢复与审计 |

## 19. 参考资料

| 文档 | 用途 |
| --- | --- |
| [Product Requirements](Product-Requirements) | 版本范围、发布验收、风险和约束 |
| [Feature Design](Feature-Design) | 功能优先级、参数和延期边界 |
| [Software Design](Software-Design) | 技术依赖、质量门禁、性能和已确认决策 |
| [Palette Module](Palette-Module) | 调色板实施范围与待处理事项 |
| [Typography Preview Module](Typography-Preview-Module) | 字体实施范围与验收 |
| [Data Model](Data-Model) | 数据契约、生命周期和待确认项 |
| [Deployment](Deployment) | CI/CD、Pages 发布和恢复问题 |
| [Design System](Design-System) | 共享 UI、响应式与视觉验收 |
| [Testing and Acceptance Strategy](Testing-Strategy) | 测试层级、质量门禁与发布判定 |
| [Development Guide](Development-Guide) | 本地开发、模块边界与日常工作流 |

