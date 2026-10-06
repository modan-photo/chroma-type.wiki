# ChromaType Wiki

> 色彩与字体的灵感工具：独立发现调色板，独立预览字体与排版样式。

- 仓库：[chroma-type](https://github.com/modan-photo/chroma-type)
- 在线站点：GitHub Pages
- 技术栈：React + TypeScript + Vite
- 许可证：MIT
- 当前阶段：功能设计

## 项目定位

**ChromaType = Chroma + Type**。

Chroma 代表色彩、色度与调色板；Type 代表字体、排版与文字样式。ChromaType 是一个纯静态、无需登录的 Web 工具，用于帮助快速完成两件事：

1. 发现、浏览、复制和生成调色板；
2. 在独立的字体工具中预览文字内容、字体与排版层级。

MVP 中调色板与字体预览是相互隔离的功能，不传递业务状态，也不生成或保存 Color × Type 组合。

项目参考并整合以下工具的特点：

| 参考工具 | 借鉴点 | ChromaType 的差异 |
| --- | --- | --- |
| [ColorDrop](https://colordrop.io/) | 精选调色板、极简浏览、快速复制 | 增加格式切换、来源和许可信息 |
| [Flat UI Colors](https://flatuicolors.com/) | 扁平化色板、格式切换、点击复制 | 支持 OKLCH、对比度与可访问性提示 |
| [Color Hunt](https://colorhunt.co/) | 四色配色、热门趋势、社区灵感 | 使用来源可追溯的开放数据与项目策划内容 |
| [Palette Vault](https://palettevault.github.io/) | OKLCH 生成、色彩工具集、WCAG 检测 | 强调静态部署和编译时调色板数据 |

ChromaType 的核心价值是：**在一个无需登录的轻量站点中，分别完成调色板发现和字体排版预览。**

## 核心功能

### 调色板发现

- 按来源隔离开放数据集与 ChromaType 自行策划的数据集；
- 用户选择一个数据集后，仅查看该来源中的精选调色板，以四色方案为主；
- 支持按色相、明度、饱和度、标签筛选；
- 支持无限滚动或分页加载；
- 每个调色板卡片显示色块、HEX 色值和复制按钮。

### 调色板详情

- 查看完整调色板与每个颜色的详细信息；
- 支持 HEX、RGB、HSL、OKLCH 等格式切换；
- 一键复制单个色值或整组调色板；
- 锁定颜色、替换颜色、生成相近变体；
- 查看颜色和谐方案：单色、类似色、互补色、分裂互补、三角色等。

### 字体样式预览

- 自定义预览文本；
- 选择构建时打包的开放字体，或在当前会话临时加载本地字体文件；
- 调整字号、字重、行高、字间距；
- 预览 H1 / H2 / H3 / Body / Caption 等排版层级；
- 切换产品预设的中性浅色 / 深色背景，观察字体可读性；
- 支持导出预览截图或样式代码。

### 色彩工具

- 色值格式转换；
- 调色板生成器；
- 图片取色；
- 渐变构建器；
- 对比度检测；
- OKLCH 和谐色生成；
- 色盲模拟与可访问性辅助提示。

### 收藏、导出与本地保存

- 无需账户，使用 `localStorage` 保存收藏；
- 收藏调色板和保留最近使用记录；
- 支持导入 / 导出 JSON 配置；
- 导出 CSS Variables；
- 导出 Tailwind 配置片段；
- 导出调色板图片或字体预览图。

### 响应式与主题

- 移动端、平板、桌面端自适应；
- 支持浅色 / 深色主题；
- 键盘可操作；
- 语义化 HTML 与可访问性优先。

## 功能设计原则

1. **静态优先**：不依赖后端，所有核心功能在浏览器端完成。
2. **本地优先**：收藏、配置、历史记录默认保存在本地。
3. **实时预览**：调色板与字体模块分别提供即时反馈，二者不共享业务状态。
4. **零账号门槛**：打开即用，不强制登录。
5. **可访问性**：对比度、键盘导航、语义结构是基础能力。
6. **开放格式**：支持复制、导入、导出，避免数据锁定。
7. **移动友好**：小屏幕下依然能完成浏览、复制和预览。
8. **国际化就绪**：MVP 使用 i18n 管理全部文案并优先交付简体中文，英文界面后续扩展。

## 非目标

MVP 阶段暂不包含：

- 用户注册与登录系统；
- 云端数据库与在线协作；
- 社区评论、点赞、关注等社交功能；
- 付费订阅与复杂权限；
- 服务端图片处理。

## 技术栈

| 层级 | 选型 |
| --- | --- |
| 框架 | React + TypeScript |
| 构建 | Vite |
| 路由 | React Router，GitHub Pages 下使用 HashRouter |
| 样式 | Tailwind CSS + CSS Variables |
| 状态 | Zustand + persist |
| 色彩计算 | culori / colorjs.io |
| 字体 | 构建时打包的开放字体 + 会话级本地字体预览 |
| 测试 | Vitest + Testing Library |
| 国际化 | i18n，MVP 完整交付简体中文 |
| 部署 | GitHub Pages |
| CI/CD | GitHub Actions |

## 快速开始

```bash
git clone https://github.com/modan-photo/chroma-type.git
cd chroma-type
npm install
npm run dev
```

构建与预览：

```bash
npm run build
npm run preview
```

## 文档导航

| 页面 | 内容 |
| --- | --- |
| [Product Requirements](Product-Requirements) | 产品目标、用户画像、核心场景 |
| [Feature Design](Feature-Design) | 功能清单、交互流程、优先级 |
| [Information Architecture](Information-Architecture) | 页面结构、导航、内容组织 |
| [Design System](Design-System) | 色彩、字体、间距、组件规范 |
| [Technical Architecture](Technical-Architecture) | 技术选型、模块划分、构建部署 |
| [Data Model](Data-Model) | 调色板、字体、收藏、配置数据结构 |
| [Routes and Pages](Routes-and-Pages) | 路由表与页面职责 |
| [Palette Module](Palette-Module) | 调色板浏览、详情、生成、复制 |
| [Typography Preview Module](Typography-Preview-Module) | 字体选择、样式控制、实时预览 |
| [Color Tools Module](Color-Tools-Module) | 转换、取色、渐变、对比度、和谐色 |
| [State and Storage](State-and-Storage) | Zustand、localStorage、导入导出 |
| [Deployment](Deployment) | GitHub Pages 构建与部署 |
| [Roadmap](Roadmap) | 版本规划与里程碑 |
| [FAQ](FAQ) | 常见问题与排错 |

## 功能设计状态

| 模块 | 状态 | 文档 |
| --- | --- | --- |
| 调色板发现 | 规划中 | [Palette Module](Palette-Module) |
| 调色板详情 | 规划中 | [Palette Module](Palette-Module) |
| 字体样式预览 | 规划中 | [Typography Preview Module](Typography-Preview-Module) |
| 色彩工具 | 规划中 | [Color Tools Module](Color-Tools-Module) |
| 收藏与本地保存 | 规划中 | [State and Storage](State-and-Storage) |
| 导出功能 | 规划中 | [Feature Design](Feature-Design) |
| GitHub Pages 部署 | 规划中 | [Deployment](Deployment) |

## Roadmap

### v0.1 MVP

- 调色板列表与详情；
- 色值复制与格式切换；
- 字体预览基础能力；
- 本地收藏；
- GitHub Pages 自动部署。

### v0.2

- 搜索、筛选、排序；
- 色彩工具：转换、渐变、对比度；
- 导出 CSS Variables / JSON / PNG；
- 深色模式与响应式优化。
- 英文界面与语言切换。

### v0.3

- 图片取色；
- OKLCH 调色板生成；
- 字体预览预设增强；
- PWA 与离线缓存。

### v1.0

- 完整文档；
- 可访问性审计；
- 稳定数据格式；
- 自动化测试与发布流程。
