# Data Model — ChromaType

| 字段 | 内容 |
| --- | --- |
| 版本 | 0.2 |
| 状态 | Draft |
| 日期 | 2026-10-08 |
| 关联需求 | [Product Requirements](Product-Requirements) |
| 关联软件设计 | [Software Design](Software-Design) |
| 调色板模块 | [Palette Module](Palette-Module) |
| 字体模块 | [Typography Preview Module](Typography-Preview-Module) |
| 目标版本 | v0.1 MVP，兼顾 P1 数据扩展 |

## 1. 文档目的

本文定义 ChromaType 的数据对象、字段、关系、约束、生命周期、转换和校验边界，为 JSON Schema、TypeScript 类型、构建脚本、运行时读取和测试提供统一依据。

ChromaType 是纯前端静态应用，不存在业务数据库或服务端数据模型。本文所称“持久数据”是进入版本控制或随静态站点发布的项目数据；用户交互状态只存在于 URL 或浏览器内存中。

本文不重复完整的字体文件 SHA-256 清单和页面行为。固定文件明细以 Software Design 为准，功能交互分别以 Palette Module 和 Typography Preview Module 为准。

## 2. 范围与原则

### 2.1 覆盖范围

本文覆盖：

- 调色板数据集 manifest、源记录、运行时产物和 P1 导出对象；
- 对比度计算结果；
- 排版层级状态和会话字体；
- 内置 typeface 元数据、字体文件记录、来源提交、校验和及构建生成的全局字体清单；
- i18n 资源集合；
- URL 状态、页面内存状态和临时导出资源；
- 构建期与运行时的数据转换、校验和错误边界。

本文不覆盖：

- 数据库表、服务端 API、用户账号、权限或云端同步；
- 收藏、最近使用、用户偏好或分析事件模型；
- 颜色和字体的联合对象；
- 尚未进入设计阶段的高级色彩工具数据模型。

### 2.2 数据设计原则

1. **来源隔离：** 调色板始终属于唯一数据集，不存在跨来源聚合实体。
2. **构建生成：** 调色板规范化值和派生字段只由项目构建产生，运行时只读。
3. **顺序稳定：** `paletteIndex`、`colors` 和导出颜色数组均保留定义顺序。
4. **许可可追溯：** 数据集和 typeface 必须关联来源、版本、许可证与归属信息。
5. **用户数据不持久化：** 预览文本、本地字体、参数和观察模式不进入持久存储。
6. **模块隔离：** 调色板对象不得包含字体状态，字体对象不得包含调色板颜色。
7. **显式版本：** 可发布的调色板结构、字体全局清单和 P1 JSON 导出带 `schemaVersion`。
8. **完整精度：** 计算字段保留完整精度，格式化值只用于显示和导出。

## 3. 数据域总览

### 3.1 数据域

| 数据域 | 数据类型 | 所有者 | 生命周期 |
| --- | --- | --- | --- |
| 调色板源数据 | JSON、许可证原文 | 仓库维护者 | 版本控制，构建输入 |
| 调色板运行时数据 | 生成 JSON | 调色板构建器 | 构建生成，随站点发布 |
| 内置字体数据 | WOFF2、JSON、许可证、校验和 | 仓库维护者 | 版本控制并随站点发布 |
| 内置字体全局清单 | 生成 JSON | 字体构建器 | 构建生成，随站点发布 |
| 翻译资源 | JSON | i18n 模块 | 构建时打包 |
| URL 状态 | Hash 路径与 P1 查询参数 | Router | 浏览器历史会话 |
| 页面交互状态 | React 局部状态 | 对应页面 | 页面或当前应用会话 |
| 会话字体 | `ArrayBuffer`、`FontFace` 引用 | 字体预览页 | 当前文档，替换或卸载时释放 |
| 导出数据 | 文本或临时 Blob/Object URL | 导出组件 | 用户操作期间，完成或卸载时释放 |

### 3.2 关系图

```mermaid
flowchart LR
    Dataset[DatasetManifest] -->|paletteIndex| Source[PaletteSourceRecord]
    Dataset -->|id = datasetId| Generated[GeneratedPalette]
    Generated --> Contrast[ContrastResult × 6]
    Dataset --> Export[PaletteExportV1]
    Generated --> Export

    Manifest[TypefaceManifest] -->|typefaces 1..N| Typeface[TypefaceMetadata]
    Typeface --> Font[TypefaceFont 1..9]
    Typeface --> Origin[TypefaceSource]
    Font --> Checksum[checksums.sha256]

    Level[TypographyLevelState × 8] --> Preview[Typography Page State]
    Session[SessionFont 0..1] --> Preview
    Manifest --> Preview
    Typeface --> Preview

    I18n[I18nResourceSet] --> UI[Application UI]

    Generated -. 不连接 .- Preview
```

### 3.3 基数与所有权

| 关系 | 基数 | 约束 |
| --- | --- | --- |
| 数据集 → 调色板 | 1 对多 | 每个调色板只属于一个数据集 |
| 数据集 → `paletteIndex` | 1 对 1 | 索引包含该数据集调色板 ID 的稳定顺序 |
| 调色板 → 颜色 | 1 对 4 | 恰好四个不透明颜色，顺序不可变 |
| 调色板 → 对比度结果 | 1 对 6 | 四色生成六个无序颜色对 |
| Typeface → 字体文件 | 1 对 1..9 | normal 样式；字重从 100～900 常见百位值中选择且不重复 |
| Typeface → 来源 | 1 对 1 | 固定仓库与完整提交 |
| 字体全局清单 → Typeface | 1 对 1..N | 稳定顺序、唯一 ID，默认项必须存在 |
| 字体预览页 → 层级状态 | 1 对 8 | H1～H6、Body、Caption 各一项 |
| 字体预览页 → 会话字体 | 1 对 0 或 1 | 新文件替换旧文件 |

## 4. 调色板数据字典

### 4.1 `DatasetManifest`

定义一个来源隔离的数据集及其内容索引。

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `schemaVersion` | string | 是 | 数据结构版本 |
| `id` | string | 是 | 全局稳定唯一；同时用于目录、路由和导出 |
| `name` | string | 是 | 数据集展示名称 |
| `provider` | string | 是 | 来源方 |
| `sourceVersion` | string | 是 | 固定的上游版本、提交或快照标识 |
| `sourceUrl` | string | 是 | 原始来源链接 |
| `license` | string | 是 | 许可证名称或标识 |
| `attribution` | string | 是 | 产品内展示的归属说明 |
| `paletteIndex` | string[] | 是 | 本数据集中调色板 ID 的有序索引 |

#### 完整性规则

- `id` 在全部数据集中唯一；
- `paletteIndex` 中的 ID 在数组内不得重复；
- `paletteIndex` 的每个 ID 必须能解析到同一数据集中的调色板；
- 数据集不得索引其他来源的调色板；
- `sourceVersion`、`sourceUrl`、`license` 和 `attribution` 缺失时阻止构建；
- `ChromaType Curated` 若纳入首发，也使用同一 manifest 结构并作为独立数据集。

### 4.2 `PaletteSourceRecord`

定义进入调色板构建过程的单条源记录。

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `id` | string | 是 | 在所属数据集中稳定且唯一 |
| `name` | string | 是 | 调色板展示名称 |
| `colors` | string[4] | 是 | 恰好四个可解析的不透明源颜色 |
| `tags` | string[] | 否 | 来源标签；展示时保留来源原文 |

数据集归属由源文件所在的 `data/palettes/<datasetId>/` 目录提供，不允许一条源记录通过字段改写到其他数据集。

### 4.3 `GeneratedPalette`

定义构建完成后供浏览器读取的不可变调色板对象。

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `schemaVersion` | string | 是 | 运行时产物版本 |
| `datasetId` | string | 是 | 必须引用所属 `DatasetManifest.id` |
| `id` | string | 是 | 必须与 `paletteIndex` 中的值一致 |
| `name` | string | 是 | 展示名称 |
| `colors` | string[4] | 是 | 大写六位 HEX，保持源顺序 |
| `tags` | string[] | 是 | 归一化且去重后的来源标签 |
| `searchText` | string | 是 | 构建生成的 P1 检索文本 |
| `hueClasses` | string[] | 是 | 构建生成的 P1 色相分类 |
| `lightnessClass` | string | 是 | `dark`、`balanced` 或 `bright` |
| `saturationClass` | string | 是 | `soft`、`balanced` 或 `vivid` |
| `meanLightness` | number | 是 | 未舍入的平均 OKLCH L |
| `meanChroma` | number | 是 | 未舍入的平均 OKLCH C |

#### 运行时约束

- 对象在浏览器中视为只读；
- UI 不向对象写入选择、收藏、编辑或字体状态；
- 列表和详情必须验证 `datasetId` 与当前路由一致；
- 单条对象损坏时隔离该记录，manifest 或数据集索引损坏时停止加载相应数据集；
- P1 字段可随 MVP 产物生成，但 MVP 不展示搜索、筛选和排序入口。

### 4.4 `PaletteExportV1`（P1）

定义单个调色板的 JSON 导出结构。

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `schemaVersion` | `"1"` | 是 | 导出格式版本 |
| `datasetId` | string | 是 | 来源数据集标识 |
| `sourceVersion` | string | 是 | 数据集来源版本 |
| `paletteId` | string | 是 | 调色板标识 |
| `name` | string | 是 | 调色板名称 |
| `colors` | string[4] | 是 | 原始顺序的大写六位 HEX |
| `license` | string | 是 | 来源许可证 |
| `attribution` | string | 是 | 归属说明 |

该对象每次只表示一个调色板，不联合不同数据集。它属于 P1，不构成 MVP 可用功能。

### 4.5 `ContrastResult`

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `foreground` | string | 是 | 颜色对中的前景 HEX |
| `background` | string | 是 | 颜色对中的背景 HEX |
| `ratio` | number | 是 | 使用完整精度计算的对比度 |
| `normalAA` | boolean | 是 | `ratio >= 4.5` |
| `normalAAA` | boolean | 是 | `ratio >= 7` |
| `largeAA` | boolean | 是 | `ratio >= 3` |
| `largeAAA` | boolean | 是 | `ratio >= 4.5` |

`ContrastResult` 是运行时派生值，不写入源调色板。六个结果代表颜色对级别的判断，不构成整个调色板或产品的 WCAG 合规声明。

## 5. 字体与排版数据字典

### 5.1 `TypographyLevelState`

| 字段 | 类型 | 必填 | 有效值 |
| --- | --- | --- | --- |
| `level` | string | 是 | `h1`～`h6`、`body`、`caption` |
| `fontSizePx` | number | 是 | 10～160，步长 1 |
| `fontWeight` | number | 是 | 100、200、300、400、500、600、700、800、900；统一使用预设值，不受当前字体实际文件档位限制 |
| `lineHeight` | number | 是 | 1.00～2.00，步长 0.05 |
| `letterSpacingEm` | number | 是 | -0.10～0.20，步长 0.01 |

默认值：

| 层级 | `fontSizePx` | `fontWeight` | `lineHeight` | `letterSpacingEm` |
| --- | ---: | ---: | ---: | ---: |
| `h1` | 64 | 600 | 1.10 | -0.03 |
| `h2` | 48 | 600 | 1.15 | -0.02 |
| `h3` | 32 | 600 | 1.25 | -0.01 |
| `h4` | 26 | 600 | 1.30 | 0 |
| `h5` | 22 | 600 | 1.35 | 0 |
| `h6` | 18 | 600 | 1.40 | 0.01 |
| `body` | 18 | 400 | 1.60 | 0 |
| `caption` | 14 | 400 | 1.40 | 0.01 |

表中 400/600 是语义层级的预设默认值。初始化或切换字体时保持这些值，不因当前字体缺少对应文件而改写状态；浏览器按照 CSS 字体匹配规则完成实际渲染。控件值在进入状态前钳制到有效范围。数值状态不包含 `px`、`em` 等显示字符串。

### 5.2 `SessionFont`

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `familyName` | string | 是 | 会话内生成的非持久名称，不暴露本地路径 |
| `fileName` | string | 是 | 仅用于当前页面提示 |
| `format` | string | 是 | `woff2`、`woff`、`ttf` 或 `otf` |
| `sizeBytes` | number | 是 | 不得超过 20 MiB |
| `fontFace` | `FontFace` | 是 | 当前文档内的字体对象引用 |
| `status` | string | 是 | `loading`、`ready` 或 `error` |

#### 生命周期规则

- 同一时间最多一个 `SessionFont`；
- 扩展名和大小校验通过后才读取二进制；
- `FontFace` 加载成功后才进入 `ready` 并应用于预览；
- 新文件成功替换旧文件时，旧对象从 `document.fonts` 移除并释放引用；
- 失败对象被丢弃，先前有效字体和其他预览状态保留；
- 文件内容、对象引用和预览状态不得进入持久存储、日志或分析事件。

### 5.3 `TypefaceMetadata`

每个随应用打包的 typeface 使用一个 `metadata.json`。核心字段设计来源于 Google Fonts 的字体元数据说明及 `METADATA.pb` 模型，但 ChromaType 使用标准 JSON 并以自身 Schema 和构建校验为实现基线；可选 `family`、`type` 是为字体卡片页脚增加的项目扩展。

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `name` | string | 是 | typeface 名称 |
| `family` | string | 否 | 卡片页脚的上层字族，如 `IBM Plex` |
| `type` | string | 否 | 卡片页脚的字型，如 `sans`、`serif`、`mono` 或 `sans condensed` |
| `designer` | string | 是 | 设计者或设计团队 |
| `license` | string | 是 | 项目登记的开放许可证代码；须与同目录许可证文本一致 |
| `category` | string | 是 | 大写字体分类代码 |
| `date_added` | string | 是 | `YYYY-MM-DD`；记录该 typeface 加入项目的日期 |
| `fonts` | `TypefaceFont[]` | 是 | 不得为空；每个实际打包文件对应一项 |
| `subsets` | string[] | 是 | 字符子集 |
| `source` | `TypefaceSource` | 是 | 固定来源仓库和提交 |

Google Fonts 中重复的 `fonts { ... }` 映射为对象数组，重复的 `subsets: "..."` 映射为字符串数组。该来源只用于结构设计，不产生运行时 Google Fonts API 或字体请求。

### 5.4 `TypefaceFont`

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `name` | string | 是 | 字体家族名称 |
| `style` | string | 是 | MVP 固定为 `normal` |
| `weight` | number | 是 | 100、200、300、400、500、600、700、800 或 900；同一 typeface 内唯一 |
| `filename` | string | 是 | 必须解析到同目录实际字体文件 |
| `post_script_name` | string | 是 | 上游字体的 PostScript 名称 |
| `full_name` | string | 是 | 上游字体完整名称 |
| `copyright` | string | 是 | 上游字体版权原文 |

`post_script_name`、`full_name` 和 `copyright` 必须从固定上游文件和官方资料抄录，不得由 `filename` 推断。

### 5.5 `TypefaceSource`

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `repository_url` | string | 是 | 该字体的固定上游来源仓库 URL |
| `commit` | string | 是 | 构建所依据的完整提交哈希 |

已验证的 IBM Plex 初始基线：

| Typeface | 包版本 | `commit` | 已验证文件数 |
| --- | --- | --- | ---: |
| IBM Plex Sans SC | `@ibm/plex-sans-sc@1.1.0` | `222657a016f31e6d913ede88520de7dec84dc81b` | 4 |
| IBM Plex Serif | `@ibm/plex-serif@2.0.0` | `434af578549afcfdabd281f386e0ff7314fd20b0` | 4 |
| IBM Plex Mono | `@ibm/plex-mono@2.5.0` | `2f9ba1b25957d958db71a849e85d72e3ecfb845a` | 4 |
| IBM Plex Sans Condensed | `@ibm/plex-sans-condensed@2.0.0` | `bb3ab6404e1881ea286f8742dc839e09057db6dd` | 4 |

### 5.6 `TypefaceManifest`

`public/generated/fonts/manifest.json` 是构建生成的内置字体集合入口。它不替代单项 `metadata.json`，也不由人工编辑。

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `schemaVersion` | string | 是 | MVP 固定为 `1` |
| `defaultTypefaceId` | string | 是 | MVP 固定为 `ibm-plex-sans-sc`；必须引用清单内条目 |
| `typefaces` | `TypefaceManifestEntry[]` | 是 | 至少一项，按产品显示顺序排列 |

`TypefaceManifestEntry`：

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `id` | string | 是 | 稳定、小写、连字符分隔；与 typeface 目录名一致且全局唯一 |
| `name` | string | 是 | 从单项 `metadata.json.name` 派生 |
| `family` | string | 否 | 从单项 `metadata.json.family` 派生；缺失时省略 |
| `type` | string | 否 | 从单项 `metadata.json.type` 派生；缺失时省略 |
| `metadataPath` | string | 是 | 相对于应用 base，不以 `/` 开头；必须解析到对应元数据 |
| `license` | string | 是 | 从单项元数据派生 |
| `category` | string | 是 | 从单项元数据派生 |
| `styles` | string[] | 是 | 从 `fonts[].style` 去重并稳定排序；MVP 仅为 `normal` |
| `weights` | number[] | 是 | 从 `fonts[].weight` 去重并升序排列；值限于 100、200、300、400、500、600、700、800、900 |

IBM Plex Sans SC 固定为默认项；其余首发字体与显示顺序由 `FONT-ISSUE-001` 固定。构建时间、绝对 URL、本地文件系统路径、用户会话字体和字体二进制不得写入清单。相同输入必须生成字节级一致的 JSON。

### 5.7 `TypefaceChecksumManifest`

`checksums.sha256` 是与 `metadata.json` 分离的 UTF-8、LF 文本文件，每行格式如下，并按文件名字典序排列：

```text
<64 位小写 SHA-256>  <filename>
```

构建只接受 `metadata.json` 已声明且同时存在于校验清单的字体文件。缺少条目、未声明文件、摘要不匹配或文件名不一致均为构建错误。现有四个 IBM Plex typeface 的 16 个 400/500/600/700 文件是已验证基线；完整首发目录及每项精确数据由 `FONT-ISSUE-001` 固定。

## 6. 国际化数据字典

### 6.1 `I18nResourceSet`

| 字段 | 类型 | 必填 | 约束与含义 |
| --- | --- | --- | --- |
| `locale` | string | 是 | MVP 固定为 `zh-CN` |
| `namespace` | string | 是 | `common`、`palettes`、`typography`、`about` |
| `messages` | object | 是 | 语义化层级键到界面文案的映射 |

### 6.2 资源规则

- 四个命名空间随应用构建打包，不通过远程 backend 加载；
- `lng` 与 `fallbackLng` 均为 `zh-CN`；
- `saveMissing` 为 `false`；
- 开发环境缺失键时警告并回退显示键名；
- 构建检查发现 MVP 缺失键时失败；
- 字体名称、许可证名称和其他专有名称保留官方原文；
- 用户预览文本不是翻译资源，也不得发送给翻译服务；
- P1 英文资源启用前必须与 `zh-CN` 保持相同命名空间和键集合。

## 7. 静态存储设计

### 7.1 调色板源数据

```text
data/palettes/<datasetId>/
├─ manifest.json
├─ palettes.json
└─ LICENSE（或来源许可证原文）

schemas/
```

- 每个来源占用独立目录；
- 源数据和许可证进入版本控制；
- `schemas/` 保存数据集和调色板 JSON Schema；
- 普通构建不联网抓取上游最新数据。

### 7.2 调色板运行时产物

```text
public/generated/palettes/
├─ <数据集索引文件，名称 TBD>
└─ <各来源独立 JSON，文件拆分方式 TBD>
```

应用先读取数据集索引，再根据活动 `datasetId` 加载该来源内容。不得合并或预取其他来源。数据集索引的精确字段与生成文件命名尚未在现有资料中定义，见 `DATA-ISSUE-001`。

### 7.3 内置字体

```text
public/fonts/<typeface>/
├─ metadata.json
├─ checksums.sha256
├─ LICENSE.txt
└─ <one or more normal WOFF2 files at common weights>

public/generated/fonts/
└─ manifest.json
```

完整首发目录与资源总量在 `FONT-ISSUE-001` 关闭后固定。构建先验证全部单项资源，再生成全局清单。字体目录只按可见卡片以预设 400 触发所需字体资源；字体详情以九个预设值渲染，并只加载浏览器为当前 typeface 匹配到的实际字体文件，不在首次进入时并行加载其他 typeface 的全部资源。

### 7.4 翻译资源

```text
src/i18n/locales/zh-CN/
├─ common.json
├─ palettes.json
├─ typography.json
└─ about.json
```

### 7.5 用户持久数据

不适用。MVP 不创建收藏、最近使用、主题偏好、语言偏好、账号或其他用户持久数据。

## 8. 瞬态与 URL 数据

### 8.1 状态清单

| 状态 | 存放位置 | URL 恢复 | 刷新后 | 模块边界 |
| --- | --- | --- | --- | --- |
| 活动数据集 | Hash 路径 | 是 | 恢复 | 调色板 |
| 活动调色板 | Hash 路径 | 是 | 恢复 | 调色板 |
| 当前内置字体 | Hash 路径 | 是 | 恢复 | 字体 |
| P1 搜索／筛选／排序 | 查询参数 | 是 | 恢复 | 调色板 |
| 列表批次与滚动位置 | 页面内存 | 否 | 清除 | 调色板 |
| 色值显示格式 | 页面内存 | 否 | 清除 | 调色板 |
| 预览文本与当前预设 | 页面内存 | 否 | 清除 | 字体 |
| 八层级参数 | 页面内存 | 否 | 清除 | 字体 |
| 当前字重与字号 | 页面内存 | 否 | 清除 | 字体 |
| 会话字体 | 页面内存与 `FontFaceSet` | 否 | 清除 | 字体 |
| 观察模式 | 页面内存 | 否 | 清除 | 字体 |
| 复制与错误反馈 | 组件状态 | 否 | 清除 | 当前操作 |

### 8.2 URL 数据

| 数据 | 表达方式 | 示例结构 |
| --- | --- | --- |
| 活动数据集 | 路径参数 | `#/palettes/:datasetId` |
| 活动调色板 | 路径参数 | `#/palettes/:datasetId/:paletteId` |
| 当前内置字体 | 路径参数 | `#/typography/:typefaceId` |
| P1 查询条件 | 查询参数 | 精确参数名 `TBD` |

路由状态不得携带字体文件、预览文本或排版参数，也不得在调色板与字体模块之间复制业务状态。

### 8.3 临时二进制与对象 URL

- 用户字体通过 `File.arrayBuffer()` 进入浏览器内存，不上传；
- `FontFace` 在替换或页面卸载时从 `FontFaceSet` 移除并释放引用；
- P1 导出所需 Blob/Object URL 在下载完成或组件卸载后释放；
- 不把二进制、Object URL 或对象引用序列化到 URL、存储、日志或分析事件。

## 9. 数据转换

### 9.1 调色板构建转换

```mermaid
flowchart LR
    Source[来源目录与 manifest] --> Schema[Schema 校验]
    Schema --> Business[业务规则校验]
    Business --> Hex[HEX 规范化]
    Hex --> Oklch[OKLCH 派生]
    Oklch --> Tags[标签归一化]
    Tags --> Output[来源隔离运行时 JSON]
    Schema --> Report[诊断报告]
    Business --> Report
```

| 阶段 | 输入 | 输出 | 失败行为 |
| --- | --- | --- | --- |
| Schema 校验 | manifest 与源记录 | 类型和必填项通过的数据 | 错误阻止构建 |
| 业务校验 | Schema 合法数据 | ID、归属、颜色、许可合法的数据 | 错误阻止构建 |
| HEX 规范化 | 可解析不透明颜色 | 大写六位 HEX | 非法或 Alpha 颜色阻止构建 |
| OKLCH 派生 | 完整精度颜色 | 平均 L/C 与分类字段 | 错误阻止构建 |
| 标签归一化 | 来源标签 | 去首尾空格、合并空白、英文忽略大小写去重 | 警告或错误按构建规则记录 |
| 来源隔离输出 | 规范化对象 | 数据集索引和各来源 JSON | 写入失败使构建失败 |

相同输入与锁定依赖必须生成相同数据内容；构建时间只进入独立报告，不进入运行时数据集。现有资料同时要求运行时 `tags` 归一化和展示时保留来源原文，但尚未定义两种表示如何共存，见 `DATA-ISSUE-004`。

### 9.2 色彩派生规则

| 派生值 | 规则 |
| --- | --- |
| 明度 | 四色 OKLCH L 平均；`< 0.40` 为 dark，`0.40 ≤ L < 0.70` 为 balanced，`≥ 0.70` 为 bright |
| 饱和度 | 四色 OKLCH C 平均；`< 0.06` 为 soft，`0.06 ≤ C < 0.15` 为 balanced，`≥ 0.15` 为 vivid |
| 无彩色 | 单色 C `< 0.02` 时不参与色相分类；四色均满足时标记无彩色 |
| 多色 | 至少包含三个不同的有彩色色相分类 |
| 排序 | 使用未舍入的 `meanLightness` 或 `meanChroma`；相同值保持源顺序 |

色相区间沿用 Feature Design 与 Software Design 的红、橙、黄、绿、青、蓝、紫、粉八段规则。序列化枚举值尚未固定，P1 启用前见 `DATA-ISSUE-002`。

### 9.3 色值显示转换

`GeneratedPalette.colors` 始终保存规范化 HEX。RGB、HSL 和 OKLCH 是运行时显示／复制结果，不回写对象：

- HEX：大写 `#RRGGBB`；
- RGB：0～255 整数，CSS 空格语法；
- HSL：各值最多 1 位小数；
- OKLCH：L 为百分比且最多 1 位，C 最多 3 位，H 最多 1 位；
- 去除无意义尾零；
- 内部保留完整精度，不用格式化结果继续转换；
- 不接受或输出 Alpha；
- 色域外结果标记后使用 CSS `css` 方法映射到 sRGB。

### 9.4 调色板导出映射

| 来源 | 目标 | 映射 |
| --- | --- | --- |
| `GeneratedPalette.colors` | 单色／整组文本 | 当前显示格式，保持顺序 |
| `GeneratedPalette.colors` | CSS Variables | `--palette-color-1`～`--palette-color-4`，大写 HEX |
| `DatasetManifest` + `GeneratedPalette` | `PaletteExportV1` | P1，携带数据集版本、许可和归属 |
| `DatasetManifest` + `GeneratedPalette` | Tailwind v4 片段 | P1，来源注释与顶层 `@theme` |

整组复制的文本分隔符仍由 Palette Module 的 `PAL-ISSUE-001` 跟踪，不改变底层颜色数组顺序。

### 9.5 会话字体转换

```mermaid
flowchart LR
    File[用户选择 File] --> Validate[扩展名与大小校验]
    Validate --> Buffer[File.arrayBuffer]
    Buffer --> Face[创建并加载 FontFace]
    Face --> Set[加入 document.fonts]
    Set --> Session[SessionFont ready]
    Session --> Cleanup[替换或卸载时移除并释放]
```

该转换不修改、压缩、转换或上传字体二进制。加载完成前不应用字体；失败时丢弃失败对象并保留先前有效字体。

## 10. 校验与错误边界

### 10.1 构建期校验

| 对象 | 必须校验 | 失败结果 |
| --- | --- | --- |
| `DatasetManifest` | 字段、唯一 ID、固定来源、许可、归属、索引一致性 | 阻止构建 |
| `PaletteSourceRecord` | 字段、数据集内唯一 ID、恰好四色、颜色可解析且无 Alpha | 阻止构建 |
| `GeneratedPalette` | 确定性、归属一致、HEX 和派生字段 | 阻止发布 |
| `TypefaceMetadata` | 必填字段、日期、样式、字重、文件白名单、来源提交 | 阻止构建 |
| 字体文件 | 文件名、字节数、SHA-256、许可证原文 | 阻止构建 |
| `TypefaceManifest` | 结构版本、四个唯一 ID、固定顺序、默认项、派生字段、base 相对路径与确定性 | 阻止发布 |
| `I18nResourceSet` | MVP 命名空间与翻译键完整 | 阻止构建 |

构建报告记录来源、位置、问题和严重级别。错误终止构建；不影响正确性的警告可以继续但必须进入报告。报告的精确 JSON Schema 尚未定义。

### 10.2 运行时防御

| 失败 | 边界 | 处理 |
| --- | --- | --- |
| 数据集索引损坏 | 调色板入口 | 停止数据集目录加载，显示恢复路径 |
| manifest 损坏 | 单个数据集 | 停止该数据集加载 |
| 单条调色板损坏 | 单条记录 | 隔离记录，继续提供其他有效记录 |
| 路由 ID 与对象归属不一致 | 当前页面 | 视为未找到，不泄露其他来源记录 |
| 内置字体加载失败 | 当前字体请求 | 保留先前有效字体或回退栈 |
| 字体全局清单损坏 | 字体预览入口 | 不扫描目录或猜测字体；显示可恢复错误状态 |
| 本地字体无效 | 当前文件 | 不应用并丢弃失败对象 |
| Clipboard 被拒绝 | 当前复制操作 | 显示可选择文本；不改变领域数据 |

### 10.3 不变量

- 每个 `GeneratedPalette.datasetId` 必须匹配唯一 `DatasetManifest.id`；
- 每个调色板始终包含四个颜色；
- `colors`、复制、CSS 和 P1 导出顺序一致；
- 字体预览状态中不存在调色板颜色；
- 调色板对象中不存在字体、预览文本或排版参数；
- 会话字体数量不超过一个；
- 用户内容不进入项目静态数据、持久存储或分析数据。

## 11. 版本、隐私与安全

### 11.1 结构版本

- `DatasetManifest.schemaVersion` 标识数据集结构版本；
- `GeneratedPalette.schemaVersion` 标识运行时产物版本；
- `PaletteExportV1.schemaVersion` 固定为字符串 `"1"`；
- `TypefaceManifest.schemaVersion` 在 MVP 固定为字符串 `"1"`；
- typeface 元数据以项目 Schema 和构建校验为基线，不自动跟随 Google Fonts 模型变化；
- 结构版本的兼容与迁移规则尚未定义，见 `DATA-ISSUE-003`。

### 11.2 隐私边界

- 不要求个人身份信息；
- 不接入分析 SDK，不生成用户或设备标识，不采集操作事件；
- 不采集预览文本、用户字体文件、导入内容或其他用户创作数据；
- 本地字体只沿“用户设备 → 浏览器内存 → FontFaceSet”流动；
- 导入文件始终按数据处理，不执行其中的脚本；
- GitHub Pages 可能产生的平台基础访问日志，其范围和保留遵循平台规则并由隐私说明披露。

### 11.3 许可证与归属

- 每个调色板数据集独立保存来源版本、链接、许可证和归属；
- 复制与导出绑定当前数据集上下文，不合并不同来源；
- 每个内置 typeface 保存 `metadata.json`、与其授权一致的开放许可证原文和校验和清单；
- 全局字体清单由上述单项资源派生，不重复人工维护来源或许可证事实；
- 来源或许可证缺失属于构建阻断错误，不以空字符串发布。

## 12. 待处理事项

| ID | 事项 | 影响 | 状态 |
| --- | --- | --- | --- |
| `ISSUE-003` | 确定首发开放数据集、固定版本、48 组分配、编排与最终许可证审查 | manifest 实例、内容清单与许可 | 待处理 |
| `DATA-ISSUE-001` | 定义 `public/generated/palettes/` 数据集索引的精确字段、文件名及各来源产物拆分方式 | 构建器与运行时仓储契约 | 待确认 |
| `DATA-ISSUE-002` | 固定 P1 `hueClasses` 的序列化枚举值和无彩色／多色表示 | P1 筛选、URL 与测试夹具 | P1 前确认 |
| `DATA-ISSUE-003` | 定义 `schemaVersion` 的升级、兼容和迁移策略 | 数据演进与回退 | 稳定版前确认 |
| `DATA-ISSUE-004` | 明确标签展示原文与归一化检索值的字段表示，避免构建后丢失来源写法 | 标签展示、搜索与 Schema | P1 前确认 |
| `PAL-ISSUE-001` | 固定整组复制色值的文本分隔符 | 剪贴板序列化测试 | 待确认 |
| `FONT-ISSUE-001` | 确定完整首发内置字体清单，并固定每项的来源版本、开放许可证、实际字重、文件名、字节数、SHA-256 与合计体积 | 字体构建白名单与发布门禁 | 待处理 |
| `FONT-ISSUE-002` | 固定字体详情九个预设字重渲染所需资源的渐进加载性能预算 | 性能测试与加载状态 | 待处理 |

上述 `DATA-ISSUE-002`、`DATA-ISSUE-003` 和 `DATA-ISSUE-004` 不阻塞当前 MVP 功能，但启用对应 P1 能力或承诺稳定格式前必须关闭。

## 13. 需求追踪

| 需求 ID | 数据设计位置 | 覆盖内容 |
| --- | --- | --- |
| `PR-PAL-001` | 3、4.1～4.3、7.1～7.2、10 | 数据集隔离、索引、四色与运行时读取 |
| `PR-PAL-002` | 4.3、9.4 | 单色与整组复制顺序 |
| `PR-PAL-003` | 4.1、4.3、11.3 | 数据集归属、来源和许可证 |
| `PR-PAL-004` | 4.3、9.1～9.3 | 规范化与显示转换 |
| `PR-PAL-005` | 4.3、8、9.2 | P1 查询字段、分类和 URL 状态 |
| `PR-TYP-001` | 8.1、11.2 | 临时预览文本与非持久化 |
| `PR-TYP-002` | 5.2～5.6、7.3、8.3、9.5 | 内置字体、会话字体、来源与生命周期 |
| `PR-TYP-003` | 5.1、8.1、10 | 排版参数范围、默认值和钳制 |
| `PR-TYP-004` | 5.1 | 八层级结构 |
| `PR-TYP-005` | 5.3～5.7、7.3、8 | 字体详情、预设字重、目录字段及路由状态 |
| `PR-TYP-006` | 8.1、10.3 | 观察模式为独立临时状态 |
| `PR-A11Y-001` | 4.5 | 六个对比度结果与阈值 |
| `PR-EXP-001` | 9.4 | CSS Variables 映射 |
| `PR-EXP-002` | 4.4、9.4 | P1 JSON 与 Tailwind 数据 |
| `PR-I18N-001` | 6、7.4、10 | 中文资源结构与构建门禁 |
| `PR-I18N-002` | 6.2 | P1 语言键集合一致性 |

## 14. 参考资料

| 文档 | 用途 |
| --- | --- |
| [Product Requirements](Product-Requirements) | 数据边界、内容要求、隐私和需求编号 |
| [Feature Design](Feature-Design) | 字段来源、转换规则、参数与分类阈值 |
| [Software Design](Software-Design) | 权威数据字典、静态结构、文件清单和接口边界 |
| [Palette Module](Palette-Module) | 调色板运行时状态、复制和异常行为 |
| [Typography Preview Module](Typography-Preview-Module) | 字体状态、元数据、FontFace 生命周期与参数 |
| [Routes and Pages](Routes-and-Pages) | URL 与页面状态生命周期 |
| [Design System](Design-System) | UI Token 与业务预览数据的隔离 |

## 15. 术语

| 术语 | 定义 |
| --- | --- |
| 静态数据 | 进入版本控制或随应用构建产物发布的数据 |
| 瞬态数据 | 仅存在于 URL、页面状态或浏览器内存的数据 |
| 源记录 | 构建规范化之前的项目调色板输入 |
| 运行时产物 | 构建校验和转换后供浏览器只读的数据 |
| Schema | 用于验证 JSON 字段、类型和结构的规范 |
| Typeface | 字体家族级资源及其字体文件和元数据 |
| Typeface Manifest | 构建生成的内置字体集合索引，用于运行时发现、排序和按需加载 |
| FontFaceSet | 浏览器文档中的已注册字体集合，即 `document.fonts` |
