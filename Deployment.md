# Deployment — ChromaType

| 字段 | 内容 |
| --- | --- |
| 版本 | 0.2 |
| 状态 | Draft |
| 日期 | 2026-10-08 |
| 应用 | ChromaType |
| 主仓库 | `modan-photo/chroma-type` |
| 生产平台 | GitHub Pages |
| 关联需求 | [Product Requirements](Product-Requirements) |
| 关联软件设计 | [Software Design](Software-Design) |
| 数据设计 | [Data Model](Data-Model) |
| 目标版本 | v0.1 MVP |

## 1. 文档目的

本文定义 ChromaType 从 `main` 分支进入 GitHub Actions、完成依赖安装、数据校验、自动化测试、Vite 生产构建并发布到 GitHub Pages 的部署设计。

本文面向项目维护者、前端开发者、测试人员和发布审查人员，重点说明：

- 生产环境和静态托管边界；
- 可复现的构建环境；
- 发布流水线、质量门禁和产物；
- GitHub Pages 子路径与 HashRouter 约束；
- 性能、浏览器和无障碍发布检查；
- 失败处理、生产冒烟和待确认事项。

本文描述的是目标部署设计。当前主仓库尚未配置完整流水线，不能把本文步骤视为已经可运行的实现。

## 2. 范围与边界

### 2.1 MVP 部署范围

- GitHub Pages 是唯一主生产环境；
- GitHub Actions 从 `main` 分支构建、测试并部署；
- 支持手动触发同一发布流程；
- Vite 输出静态 `dist/`；
- 生产基路径固定为 `/chroma-type/`；
- 客户端使用 HashRouter；
- 调色板数据、字体、许可证和简体中文资源均随静态产物发布；
- 发布前执行 lint、数据校验、自动化测试、性能和无障碍门禁；
- 部署后执行静态资源和核心路由冒烟检查。

### 2.2 不在 MVP 范围

- 业务后端、数据库、运行时鉴权或服务端渲染；
- Cloudflare Pages 生产部署；
- 多区域、蓝绿、金丝雀或 Kubernetes 部署；
- 运行时远程字体、翻译、调色板或分析服务；
- 自动创建预览环境；
- 真实用户监控 SDK；
- 自定义域名。启用前必须重新核对 Vite `base` 和资源链接。

### 2.3 平台可移植性

MVP 选择 GitHub Pages，但核心应用仍是标准静态产物。业务代码不得依赖 GitHub Pages 专有运行时 API。未来迁移到其他静态托管平台时，允许调整发布适配层，但不得改变调色板、字体或页面业务模型。

## 3. 当前仓库状态

### 3.1 已存在内容

截至 2026-10-07，主仓库可验证状态为：

| 项目 | 当前状态 |
| --- | --- |
| 应用脚手架 | React、React DOM、TypeScript、Vite |
| `package.json` 版本 | `0.0.0` |
| 锁文件 | 已存在 `package-lock.json` |
| 基础命令 | `dev`、`build`、`lint`、`preview` |
| Vite 配置 | 仅配置 React 插件 |
| 当前字体依赖 | 使用 `@fontsource/ibm-plex-*` 浮动依赖，尚未采用 SDD 固定的官方文件清单 |
| GitHub Actions | `.github/workflows/` 不存在 |
| Pages `base` | 未配置 |
| HashRouter | 未实现 |
| 调色板编译 | `build:palettes` 未实现 |
| i18n 校验 | 未实现 |
| 自动化测试与性能门禁 | 相关依赖和命令未配置 |

### 3.2 与目标设计的差距

| 差距 | 目标状态 | 发布影响 |
| --- | --- | --- |
| 直接依赖使用 `^` 或 `~` | 使用 SDD 固定版本并提交更新后的 lockfile | 构建不可按既定基线复现 |
| 缺少 `engines` 和 `packageManager` | Node `24.12.x`、npm `11.6.2` | CI 与本地环境可能漂移 |
| Vite 缺少 `base` | `/chroma-type/` | Pages 资源路径可能失效 |
| 缺少 HashRouter | 使用 `react-router-dom@7.18.4` | Pages 深层页面刷新与导航不满足设计 |
| 当前字体依赖与静态资源方案不一致 | 按 SDD 保存内置开放字体、逐项元数据、许可证和校验和；完整首发清单由 `FONT-ISSUE-001` 关闭 | 字体来源、体积和许可证门禁无法成立 |
| `build` 未包含数据前置校验 | i18n 与调色板校验必须先于 Vite 构建 | 无效数据可能进入产物 |
| 缺少测试和门禁 | Vitest、Testing Library、Playwright、axe、Lighthouse CI | 无法证明发布质量 |
| 缺少 Pages workflow | `main`／手动触发并发布 `dist/` | 当前不能自动部署 |

这些差距是实现任务，不表示需要修改已确认的部署方向。

## 4. 部署架构

### 4.1 静态发布架构

```mermaid
flowchart LR
    Repo[GitHub main 分支] --> Actions[GitHub Actions]
    Actions --> Install[npm ci]
    Install --> Validate[lint / i18n / 调色板校验]
    Validate --> Tests[单元 / 组件测试]
    Tests --> Build[Vite 生产构建]
    Build --> Browser[Playwright / axe]
    Browser --> Perf[Lighthouse CI]
    Perf --> Artifact[Pages artifact: dist/]
    Artifact --> Deploy[GitHub Pages 部署]
    Deploy --> Smoke[生产冒烟]
    Deploy --> BrowserRuntime[用户浏览器]
```

### 4.2 构建与运行边界

| 边界 | 职责 |
| --- | --- |
| 仓库 | 保存应用源代码、固定来源数据、Schema、字体、许可证、翻译与 lockfile |
| GitHub Actions | 安装锁定依赖、校验、测试、构建、上传报告与发布产物 |
| GitHub Pages | 托管 `dist/` 中的静态文件，不运行业务逻辑 |
| 浏览器 | 执行 HashRouter、页面交互、色彩计算、复制、会话字体与导出 |

系统不存在生产数据库、业务 API、服务端会话或运行时密钥。

### 4.3 信任与数据边界

- Actions 只处理仓库内受版本控制的数据和依赖安装结果；
- 普通构建不联网获取最新调色板或字体内容；
- 字体来源文件和调色板来源在提交前固定版本并进入仓库；
- GitHub Pages 只提供静态资源；用户字体不上传到 Pages 或 GitHub Actions；
- 不向第三方上传 axe、Lighthouse、Playwright trace、预览文本或用户文件；
- 平台可能产生基础访问日志，其范围和保留遵循 GitHub Pages 平台规则并在隐私说明中披露。

## 5. 环境与依赖基线

### 5.1 运行环境

| 项目 | 固定值 | 规则 |
| --- | --- | --- |
| Node.js | `24.12.0` | `package.json.engines.node` 声明为 `24.12.x` |
| npm | `11.6.2` | `packageManager` 声明为 `npm@11.6.2` |
| 安装命令 | `npm ci` | CI 不使用 `npm install` 更新锁文件 |
| 锁文件 | `package-lock.json` | 必须提交并与 `package.json` 一致 |

开发和 CI 不得使用忽略 engine 错误的参数绕过版本基线。

### 5.2 部署相关工具链

| 工具 | 固定版本 | 用途 |
| --- | ---: | --- |
| TypeScript | `6.0.2` | 类型检查与编译 |
| Vite | `8.3.0` | 生产构建 |
| `@vitejs/plugin-react` | `6.1.1` | React 构建集成 |
| Vitest | `5.0.3` | 单元与 Schema/构建测试 |
| jsdom | `29.1.1` | DOM 测试环境 |
| `@testing-library/react` | `16.3.3` | 组件测试 |
| `@playwright/test` | `1.63.0` | 浏览器与发布冒烟 |
| `@axe-core/playwright` | `4.13.0` | 自动无障碍检查 |
| `@lhci/cli` | `0.15.1` | Lighthouse CI 性能门禁 |

完整应用依赖和兼容依据以 Software Design 第 3.2.1 节为准。所有直接依赖必须使用精确版本，不使用 `^`、`~`、`latest` 或其他浮动范围；依赖升级单独提交并重新执行全部门禁。

### 5.3 Playwright 浏览器

Playwright 浏览器二进制由 `@playwright/test` 固定，不以 CI 主机的系统浏览器代替。目标项目包括：

| 项目 | 视口 | 用途 |
| --- | --- | --- |
| `chromium-desktop` | 1440 × 900 | 桌面主流程、剪贴板、字体与视觉基线 |
| `firefox-desktop` | 1440 × 900 | Firefox 功能与键盘回归 |
| `webkit-desktop` | 1440 × 900 | WebKit 功能与键盘回归 |
| `chromium-mobile` | 360 × 800，DPR 2 | 移动布局与触控目标 |
| `chromium-compact` | 320 × 800 | 最小宽度与内容回流 |

## 6. Vite 与路由配置

### 6.1 生产基路径

Vite 生产 `base` 固定为：

```text
/chroma-type/
```

约束：

- HTML、JavaScript、CSS、图标、字体和生成 JSON 均必须通过 Vite base 或与其兼容的路径解析；
- 禁止假设应用部署在域名根路径；
- 发布检查必须从 `/chroma-type/` 加载，而不是只在 `/` 验证；
- 启用自定义域名前必须复核并更新 base、资源链接和冒烟用例。

### 6.2 HashRouter

客户端路由使用 `react-router-dom@7.18.4` 的 HashRouter。七个页面通过 hash 表达：

| 页面 | 路由 |
| --- | --- |
| 产品入口 | `#/` |
| 数据集选择 | `#/palettes` |
| 数据集调色板 | `#/palettes/:datasetId` |
| 调色板详情 | `#/palettes/:datasetId/:paletteId` |
| 字体目录 | `#/typography` |
| 字体详情 | `#/typography/:typefaceId` |
| 产品与来源 | `#/about` |

HashRouter 避免 GitHub Pages 为客户端深层路径配置服务器回退。未知路径和无效 ID 由应用显示本地化未找到状态，不依赖服务器 404 重写。

### 6.3 静态资源路径

发布产物必须包含并正确加载：

- Vite 生成的 HTML、JavaScript 和 CSS；
- `public/generated/palettes/` 的数据集索引和来源隔离 JSON；
- `public/fonts/<typeface>/` 的字体、元数据、许可证和校验和；
- `public/generated/fonts/manifest.json` 的全局字体目录；
- 构建打包的 `zh-CN` 翻译资源；
- 应用图标和其他必要静态资源。

源代码中不得使用绕过 base 的生产根路径引用。确切产物文件名由 Vite 构建生成，不在本文固定哈希文件名。

## 7. 构建输入与输出

### 7.1 构建输入

| 输入 | 来源 | 校验 |
| --- | --- | --- |
| React/TypeScript 源码 | `src/` | 类型检查、lint、单元／组件测试 |
| 调色板源数据 | `data/palettes/<datasetId>/` | JSON Schema 与业务规则 |
| 数据 Schema | `schemas/` | 测试夹具与构建器使用 |
| IBM Plex 字体 | `public/fonts/<typeface>/` | 白名单、字节数、SHA-256、许可证、来源提交 |
| 字体全局清单 | 各 typeface 的已校验 `metadata.json` | 四个唯一 ID、默认项、顺序、派生摘要、base 相对路径、确定性 |
| 翻译资源 | `src/i18n/locales/zh-CN/` | 四个命名空间与键完整性 |
| 依赖锁定 | `package.json`、`package-lock.json` | Node/npm 与精确直接依赖 |

### 7.2 构建阶段产物

| 产物 | 位置或形式 | 用途 |
| --- | --- | --- |
| 调色板运行时数据 | `public/generated/palettes/` | 浏览器只读数据 |
| 字体运行时清单 | `public/generated/fonts/manifest.json` | 内置字体发现、排序与按需加载入口 |
| 调色板诊断报告 | JSON + 终端摘要 | 构建审查与 CI artifact |
| 生产站点 | `dist/` | 唯一 Pages 发布内容 |
| 单元／组件测试结果 | CI 输出／artifact | 质量门禁与诊断 |
| Playwright 失败资料 | 截图、视频、控制台、trace | 失败诊断 |
| axe 结果 | 完整 JSON | 无障碍审查 |
| Lighthouse 报告 | 本地 CI artifact | 性能门禁与基线记录 |
| 资源体积报告 | JavaScript、CSS、JSON、字体分类 | 预算断言 |

### 7.3 `dist/` 发布边界

- 只有生产构建生成的 `dist/` 可以上传为 Pages artifact；
- 源数据、测试夹具、开发配置和用户本地文件不得作为额外运行时内容发布；
- `dist/` 中的调色板与字体产物必须来自同一次通过门禁的构建；
- 构建时间不得写入运行时调色板数据，以保持确定性；
- 任何构建、测试或预算失败都不得产生可部署 artifact。

## 8. CI/CD 流水线

### 8.1 触发条件

| 触发 | 行为 |
| --- | --- |
| `main` 分支更新 | 执行完整构建、测试和生产发布流程 |
| 手动触发 | 执行与 `main` 相同的完整流程 |
| 其他分支或 Pull Request | 检查策略尚未在现有资料中定义，见 `DEPLOY-ISSUE-001` |

自动部署不得由未经合并的分支直接覆盖生产站点。

### 8.2 阶段顺序

```text
npm ci
→ lint
→ i18n 校验
→ 调色板编译与 Schema/业务校验
→ 字体校验与全局 manifest 生成
→ 单元与组件测试
→ Vite 生产构建
→ Playwright 浏览器／路由／键盘测试
→ axe-core 自动无障碍检查
→ Lighthouse CI 与资源预算
→ 上传 Pages artifact
→ 部署 GitHub Pages
→ 生产冒烟
```

`npm run build:palettes` 是已确认的调色板编译命令。其他校验和测试脚本的最终 npm 命令名尚未在现有资料中固定，实施时必须在 `package.json` 中显式定义，并保证阶段语义与本节一致。

### 8.3 阶段门禁

| 阶段 | 成功条件 | 失败行为 |
| --- | --- | --- |
| 安装 | `npm ci` 与 lockfile 一致 | 停止，不执行构建 |
| lint | 无阻断 lint 错误 | 停止 |
| i18n | MVP 翻译键完整 | 停止 |
| 调色板编译 | Schema、业务规则和许可证校验通过 | 停止，不保留无效产物 |
| 字体校验与清单生成 | 元数据、白名单、字节数、SHA-256、许可证通过，并生成一致的全局 manifest | 停止 |
| 单元／组件测试 | 全部测试通过 | 停止 |
| Vite 构建 | 类型检查和生产构建成功 | 停止 |
| Playwright | 规定项目与核心流程通过 | 停止并保存失败资料 |
| axe | 无 A/AA 违规；`incomplete` 已进入人工复核 | 违规阻止发布 |
| Lighthouse／预算 | 指标和体积满足第 10 章 | 停止并保存报告 |
| Pages artifact | `dist/` 上传成功 | 不部署 |
| Pages deploy | 平台确认部署成功 | 保留上一成功版本 |

任一步失败都不得绕过或通过重新标记为“非阻断”继续生产发布。

### 8.4 GitHub Actions 权限

workflow 只申请以下用途所需权限：

- 读取仓库内容；
- 写入 GitHub Pages；
- 获取 Pages 部署所需的 OIDC 身份令牌。

不得为静态部署申请仓库写入、Issues、Pull Requests、Packages 或其他无关权限。具体 workflow action 及其固定版本尚未在现有资料中定义，实施时必须显式固定，不使用浮动 `main` 引用。

### 8.5 报告与失败资料

- Playwright 失败时保留截图、视频、控制台输出和 trace；
- trace 使用 `on-first-retry`；
- axe 完整 JSON 保存为 GitHub Actions artifact，不上传第三方；
- Lighthouse CI 执行本地 `collect` 与 `assert`，报告保存为 artifact，不使用临时公共上传服务；
- 性能报告记录浏览器版本、工具版本、主机 BenchmarkIndex 和每次原始结果；
- artifact 保留期限尚未定义，见 `DEPLOY-ISSUE-002`。

## 9. 自动化质量门禁

### 9.1 单元、Schema 与组件测试

发布前至少覆盖：

- 色值格式化、对比度、OKLCH 分类和排序稳定性；
- CSS、P1 JSON/Tailwind 序列化的适用测试；
- 排版参数钳制与默认恢复；
- 非法颜色、重复 ID、跨数据集引用和缺失许可；
- 字体白名单、来源提交、文件大小和 SHA-256；
- 数据构建确定性；
- 数据集选择、复制降级、字体错误和 i18n 缺失键；
- 七个 Hash 路由、无效 ID 和详情刷新。

P1 尚未启用的界面不进入 MVP 浏览器验收，但已经作为共享序列化器实现的 P1 代码必须具有对应单元测试。

### 9.2 Playwright 门禁

自动化覆盖：

- 七个 HashRouter 页面和未知路由；
- 数据集选择、无限滚动和“加载更多”；
- 调色板详情、格式切换、复制成功与降级；
- 内置字体、会话字体、参数、观察模式和恢复；
- Tab、Shift+Tab、Enter、Space、Escape；
- Dialog 关闭后的焦点恢复；
- 不存在仅悬停可用的核心操作；
- 320px、360px 移动端和桌面布局。

视觉回归只在固定 CI 系统的 Chromium 中维护 320px、768px 和 1440px 基线，避免跨操作系统字体栅格化差异产生无效失败。

### 9.3 axe-core 门禁

- 使用 `wcag2a`、`wcag2aa`、`wcag21a`、`wcag21aa`、`wcag22aa` 标签；
- 在页面稳定以及菜单、Dialog、加载完成、错误和空数据等关键状态展开后执行；
- 所有自动检测到的 A/AA 违规均阻止发布，不按 impact 等级放行；
- `incomplete` 结果进入人工复核；
- 禁止页面级或大范围 `exclude()`；
- 临时例外必须记录规则 ID、元素、影响、原因、GitHub Issue 和移除条件。

### 9.4 人工发布检查

每个 MVP 候选版本至少人工验证：

- Chrome 与 Firefox 真实 200% 缩放；
- 仅键盘完成调色板和字体两条核心流程；
- Windows Chrome + NVDA 的标题、表单名称、错误与 live region；
- `prefers-reduced-motion`；
- 系统浅色／深色主题和字体两种观察模式；
- 真实 Clipboard；
- 真实本地字体文件；
- 当前稳定版及前一主版本浏览器的发布冒烟。

人工发现的 P0 或阻断问题同样阻止发布，自动化通过不代表整体符合 WCAG 2.2 Level AA。

## 10. 性能与资源预算

### 10.1 测试基线

| 项目 | 基线 |
| --- | --- |
| 移动视口 | 360 × 800 CSS px，DPR 2 |
| 网络 | 150ms RTT、1.6Mbps 下载、750Kbps 上传、无模拟丢包 |
| CPU | Lighthouse 模拟 4 倍降速 |
| 桌面视口 | 1440 × 900 CSS px |
| 缓存 | 冷缓存发布门禁；另执行暖缓存回归 |
| 测试对象 | 同一次 Vite 生产构建，由本地静态服务器或部署预览提供 |
| 采样 | 五个代表性路由各连续五次，以中位数判定 |

代表性路由为产品入口、数据集选择、含首批 24 项的调色板列表、调色板详情和默认字体预览。

### 10.2 指标预算

| 指标 | 发布预算 | 适用范围 |
| --- | ---: | --- |
| LCP | ≤ 2.5s | 五个路由冷缓存加载 |
| INP | ≤ 200ms | 导航、加载更多、格式切换和参数调整 |
| CLS | ≤ 0.1 | 路由开始到交互稳定，包括字体变化 |
| TBT | ≤ 200ms | 实验室加载阶段 |
| 单个主线程长任务 | ≤ 50ms | 启动、解析、计算和交互 |
| 格式切换／参数调整到画面更新 | ≤ 100ms | 4 倍 CPU 降速 |

LCP、CLS、TBT 与资源体积由 Lighthouse CI 直接断言；INP 和具体交互延迟由 Playwright 场景补充。MVP 不采集真实用户性能数据。

### 10.3 资源预算

| 资源 | 冷缓存预算 | 说明 |
| --- | ---: | --- |
| 首屏可执行 JavaScript | gzip 后 ≤ 200 KiB | 当前入口所需运行时代码 |
| 首屏 CSS | gzip 后 ≤ 50 KiB | 设计 Token 与当前入口样式 |
| 关键资源合计 | gzip 后 ≤ 300 KiB | HTML、JS、CSS、必要图标；不含异步字体和业务 JSON |
| 当前数据集首次响应 | gzip 后 ≤ 100 KiB | 不预取其他来源 |

超过任一预算时阻止发布。构建报告分别列出 JavaScript、CSS、JSON 和字体体积，不得通过把关键资源重命名为异步资源规避预算。

### 10.4 字体加载预算

- IBM Plex Sans SC 单个 WOFF2 约 3.8～4.0 MiB，不计入 300 KiB 关键资源预算，但在报告中单列；
- 应用界面 IBM Plex Sans SC 使用 `font-display: optional`，不得阻塞应用壳或造成布局偏移；
- 首页和调色板页面不加载字体预览专用字族或字重；
- 字体目录只为可见卡片以预设 400 触发资源请求，详情以九个预设值渲染且只请求当前 typeface 匹配到的实际文件，不预取完整目录；
- Slow 4G 基线下，单个 IBM Plex Sans SC 字体预览就绪预算为 25 秒；
- 用户本地字体不产生网络传输，但仍受 20 MiB 和单字体限制。

## 11. Pages Artifact 与部署

### 11.1 发布接口

| 属性 | 设计 |
| --- | --- |
| 触发 | `main` 分支更新或手动触发 |
| 构建 | GitHub Actions 执行锁定安装、校验、测试和生产构建 |
| 发布目录 | `dist/` |
| Vite base | `/chroma-type/` |
| 权限 | contents read、Pages write、OIDC deploy |
| 失败 | 不部署失败构建，保留上一成功版本 |

### 11.2 上传前检查

在上传 Pages artifact 之前必须确认：

- `dist/index.html` 存在；
- 生产资源均使用 `/chroma-type/` 兼容路径；
- 七个 HashRouter 页面可由构建产物启动；
- 调色板运行时产物存在且通过校验；
- 首发目录中全部 typeface 的元数据、许可证、校验和和 WOFF2 完整；
- 全局字体 manifest 已由已校验元数据生成，默认项、非空唯一条目、稳定顺序和路径正确；
- 简体中文翻译资源完整；
- 测试、无障碍、性能和体积门禁全部成功。

不得把失败构建上传为“供调试使用”的 Pages artifact。

### 11.3 部署语义

- artifact 上传成功后才能进入部署阶段；
- 部署阶段只消费本次 workflow 产生的 `dist/`；
- 部署失败不重新构建或修改 artifact；
- 构建或部署失败时不得删除或覆盖上一成功版本；
- GitHub Pages 生产地址的精确 URL 当前资料未固定，标记为 `TBD`。

## 12. 生产冒烟与发布验收

### 12.1 部署后冒烟

部署成功后至少验证：

1. `/chroma-type/` 返回应用入口；
2. JavaScript、CSS、图标和翻译资源无 404；
3. `#/`、`#/palettes`、`#/typography`、一个有效的 `#/typography/:typefaceId`、`#/about` 可打开；
4. 一个有效数据集列表和调色板详情可通过 hash 导航并刷新；
5. 调色板 JSON 只按当前来源加载；
6. 默认字体预览可用，字体资源路径正确；
7. 全局字体 manifest 可加载并包含已批准的首发 typeface；目录卡片和详情加载符合按需规则，且未触发完整字体目录下载；
8. 页面无阻断控制台异常；
9. 未知 hash 显示应用内未找到状态，而不是空白页。

用于冒烟的具体 `datasetId` 和 `paletteId` 依赖 `ISSUE-003` 的首发内容清单，在关闭该事项后固定为测试夹具。

### 12.2 发布通过条件

- 完整 CI/CD 流水线成功；
- Pages 部署状态成功；
- 生产冒烟成功；
- 人工发布检查完成；
- 不存在已知 P0、阻断缺陷或未审查的 axe A/AA 违规；
- 数据集和字体许可证清单完整；
- 本次发布记录可追溯到 Git 提交和对应 workflow run。

### 12.3 发布失败

- 构建或部署前失败：不上传、不部署，上一生产版本保持不变；
- Pages 部署失败：报告失败，上一成功部署继续提供服务；
- 部署后冒烟失败：停止宣布发布成功并触发恢复流程；具体自动恢复或重新部署上一 artifact 的机制尚未确定，见 `DEPLOY-ISSUE-003`。

## 13. 安全、隐私与供应链

### 13.1 最小权限

- workflow 默认只读仓库；
- 只有部署阶段获得 Pages write 与 OIDC 所需权限；
- 不在客户端产物中嵌入 GitHub token、凭据或私密配置；
- 静态应用不需要业务密钥。

### 13.2 依赖与构建供应链

- 使用精确直接依赖和已提交 lockfile；
- CI 只使用 `npm ci`；
- 不忽略 Node engine 不匹配；
- 依赖升级单独提交并重新执行全部门禁；
- GitHub Actions 的具体 action 必须固定版本，精确引用策略见 `DEPLOY-ISSUE-004`；
- 普通构建不从上游下载调色板或字体“最新版本”。

### 13.3 用户数据

- 不接入分析 SDK、统计 Cookie、远程翻译或用户数据服务；
- 用户本地字体只在浏览器内存处理，不进入构建、日志或 Pages；
- 预览文本和用户创作内容不采集；
- 自动化测试只能使用仓库测试夹具，不使用真实用户文件。

## 14. 运维与恢复

### 14.1 日常监控边界

MVP 不部署应用级监控、日志收集或告警 SDK。可用的发布证据包括：

- GitHub Actions workflow 状态；
- Pages deployment 状态；
- 自动化测试与构建报告；
- 部署后冒烟结果；
- 用户主动提交的 GitHub Issues；
- GitHub Pages 可能提供的基础访问日志。

### 14.2 恢复原则

- 发布失败不应修改当前成功站点；
- 生产恢复以最近一个已验证的成功 Git 提交和构建产物为依据；
- 不直接在 Pages 产物上手工修改生产文件；
- 修复后重新执行完整流水线，不跳过失败门禁；
- 自动回滚、artifact 重部署和紧急 hotfix 的具体操作手册为 `TBD`。

### 14.3 缓存与更新

- 文件名哈希与静态缓存行为由 Vite 生产构建和 Pages 托管提供；
- HTML、生成 JSON、字体及许可证的具体 Cache-Control 策略由 GitHub Pages 控制，当前项目未定义自定义响应头；
- 暖缓存回归用于确认带有效缓存标识的资源不会被无故重复下载；
- 发布后发现缓存导致版本混用时，不通过改变业务数据绕过，应检查产物引用和平台缓存行为。

## 15. 待确认事项

| ID | 事项 | 影响 | 状态 |
| --- | --- | --- | --- |
| `ISSUE-003` | 完成首发数据集清单和固定测试记录 | 生产冒烟夹具与许可证门禁 | 待处理 |
| `FONT-ISSUE-001` | 确定完整首发内置字体清单及逐项来源、许可、字重、文件白名单、字节数、SHA-256 和总量 | 字体构建与发布门禁 | 待处理 |
| `FONT-ISSUE-002` | 固定九个预设字重渲染所需资源的渐进加载预算 | Lighthouse／Playwright 性能门禁 | 待处理 |
| `DEPLOY-ISSUE-001` | 确定 Pull Request 与非 `main` 分支的 CI 检查策略 | 合并前质量反馈 | 待确认 |
| `DEPLOY-ISSUE-002` | 确定 Playwright、axe、Lighthouse 和构建报告 artifact 的保留期限 | 审计与存储成本 | 待确认 |
| `DEPLOY-ISSUE-003` | 定义部署后冒烟失败时的自动回滚或上一 artifact 重部署流程 | 生产恢复时间 | 待确认 |
| `DEPLOY-ISSUE-004` | 固定 GitHub Actions action 的精确引用方式和版本更新策略 | CI 供应链与可复现性 | 待确认 |
| `DEPLOY-ISSUE-005` | 定义各校验、测试和报告脚本的最终 npm 命令名 | workflow 实现与本地复现 | 待确认 |

GitHub Pages 平台、`main` 生产分支、`dist/` 发布目录、Vite base、HashRouter、Node/npm 基线和质量门禁已经确认，不属于待选方案。

## 16. 需求追踪

| 需求或决策 | 部署设计位置 | 覆盖内容 |
| --- | --- | --- |
| PRD 静态部署约束 | 2、4、6、11 | 纯前端、Pages、`dist/`、子路径 |
| `OQ-08` | 2、6、8、11 | `main`、GitHub Actions、Pages、HashRouter |
| `PR-PAL-001`～`PR-PAL-004` | 7、9、12 | 数据构建、列表／详情与路由冒烟 |
| `PR-TYP-001`～`PR-TYP-004`、`PR-TYP-006` | 7、9、10、12 | 字体资源、FontFace 流程和性能 |
| `PR-A11Y-003` | 9.2～9.4、12 | 键盘、缩放、axe 与人工检查 |
| `PR-I18N-001` | 7、8、11 | 简体中文资源校验与发布 |
| `DD-001` | 2、4 | 静态优先，无业务后端 |
| `DD-002` | 6 | HashRouter 与 `/chroma-type/` |
| `DD-003` | 7、8 | 调色板构建前置校验 |
| `DD-011` | 7、10.4、11 | 固定 IBM Plex 静态资源 |
| `DD-012` | 10 | Slow 4G 性能基线 |
| `DD-013` | 9、10、12 | Playwright、axe、Lighthouse 与人工检查 |
| `DD-014` | 5、8、13 | 精确依赖、lockfile 与 `npm ci` |

## 17. 参考资料

| 文档 | 用途 |
| --- | --- |
| [Product Requirements](Product-Requirements) | 生产平台、发布验收和非功能需求 |
| [Software Design](Software-Design) | 架构、固定工具链、质量门禁、性能预算和 Pages 接口 |
| [Data Model](Data-Model) | 构建输入、静态产物和数据校验 |
| [Routes and Pages](Routes-and-Pages) | Hash 路由与刷新行为 |
| [Palette Module](Palette-Module) | 调色板发布功能和异常路径 |
| [Typography Preview Module](Typography-Preview-Module) | 字体资源、加载和性能边界 |
| [Design System](Design-System) | 响应式、主题与视觉回归基线 |

## 18. 术语

| 术语 | 定义 |
| --- | --- |
| Pages artifact | 上传到 GitHub Pages 部署阶段的静态站点产物 |
| HashRouter | 使用 URL hash 保存客户端路由的方式 |
| 发布门禁 | 失败时阻止 artifact 上传或生产部署的检查 |
| 生产冒烟 | 部署后验证入口、资源和核心流程可用的最小检查集 |
| 冷缓存 | 测试前不存在可复用页面资源缓存的状态 |
| 暖缓存 | 重复访问时可复用有效静态资源缓存的状态 |
| OIDC | GitHub Pages 部署使用的短期身份令牌机制 |
