---
url: /mod/hub/site.md
---
# x hub site

AI 站点 — 查询 Skill 模板，创建和管理 AI 生成的网页


::: tip Hub Site Phase 2 采用 Page→Entry（增量追加）模型：模板（HTML/CSS）+ 数据（Entry 数组）+ 图片。
AI Agent 典型流程：
1. 执行 `x hub site skill ls` 获取可用的 Skill 模板列表
2. 执行 `x hub site skill info <skillId>` 获取 Skill 的提示词（content）、entrySchema 和示例 HTML 地址
3. 根据 Skill 的提示词生成单文件 HTML 页面（或包含 index.html 的 ZIP 文件）
4. （可选）按照 pageSchema 构造 templateSchema JSON，通过 `--data` 传入
5. 执行 `x hub site create --skill <skillId> --title <title> [--data <json>] <file>` 创建 Page
6. 读取输出中的 Share URL，展示给用户
7. 后续追加内容用 `x hub site entry add`；上传图片用 `x hub site media upload`；替换模板用 `x hub site template update`



注意：
- 单个模板/图片文件最大 5MB；单个 Entry JSON 最大 256KB；ZIP 分享包最大 50MB
- 创建 Page 频率限制 10/min，Entry/媒体操作 20/min，模板替换 5/min
- Entry 系统字段（entryId/createdAt/updatedAt）由服务端生成，传入会被忽略
- 模板文件名必须是扁平名，禁止包含 `/`、`\`、`..`
:::

::: tip ZIP 文件要求：如果上传的是 ZIP 文件，必须包含 index.html 作为入口页面。
单文件 HTML 直接上传即可，无需打包为 ZIP。
:::

::: tip `--data` 参数在 `site create` 和 `site template update` 中作为 templateSchema（JSON 字符串），
用于配置页面模板的元数据，可留空。Entry 的字段使用 `site entry add --field key=value` 传入，

必须符合 Skill 的 entrySchema 定义。
:::


## 例子

列出所有可用的 Skill 模板

```sh
x hub site skill ls
```

查看 Skill &lt;skillId&gt; 的详情（含提示词和 Schema）

```sh
x hub site skill info <skillId>
```

使用 Skill 模板创建站点（Page），上传 HTML/ZIP 文件

```sh
x hub site create --skill <skillId> --title <title> <file>
```

列出所有站点

```sh
x hub site ls
```

查看站点详情和条目（Entry）数量

```sh
x hub site info <siteId>
```

为站点 &lt;siteId&gt; 追加一条 Entry

```sh
x hub site entry add <siteId> --field text=<hello>
```

列出站点 &lt;siteId&gt; 的所有 Entry

```sh
x hub site entry ls <siteId>
```

上传图片到站点，返回可在 Entry 中引用的相对路径

```sh
x hub site media upload <siteId> <image>
```

替换站点模板文件（保留所有 Entry 数据）

```sh
x hub site template update <siteId> <file>
```

删除站点 &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | 查询可用的 Skill 模板。Skill 是 AI 页面生成的模板，定义了页面类型的提示词（content）、

页面 schema（pageSchema）和条目 schema（entrySchema）。典型 Skill 包括日记、简历、作品集等。

创建 Page 前需要先选择一个 Skill。 |
| [x hub site create](#x-hub-site-create) | 创建 Page — 上传 AI 生成的 HTML/ZIP 模板文件并生成分享链接。

需要先通过 `x hub site skill ls/info` 选择一个 Skill 模板。

上传成功后返回 Page ID 和分享链接（shareUrl）。Page 创建后可通过 `site entry add` 追加数据。 |
| [x hub site ls](#x-hub-site-ls) | 列出当前用户的所有 Page，返回 ID、标题、Skill、分享链接和最后更新时间 |
| [x hub site info](#x-hub-site-info) | 查看站点详情，返回：
- 基本信息（ID、标题、Skill、分享链接）
- templateSchema：页面模板配置（创建时传入，无则不显示）
- entryCount：当前 Page 的 Entry 总数
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | 删除站点。软删除，分享链接将立即失效。此操作不可恢复。 |
| [x hub site template](#x-hub-site-template) | 管理 Page 的模板文件（HTML/CSS 等）。替换模板不会影响已追加的 Entry 数据。 |
| [x hub site entry](#x-hub-site-entry) | 管理 Page 的 Entry（增量数据条目）。每个 Entry 按 Skill 的 entrySchema 约定，

含技能核心字段（如 text、mood、images）和自定义字段；系统字段 entryId/createdAt/updatedAt 由服务端生成。 |
| [x hub site media](#x-hub-site-media) | 管理 Page 的图片资源。上传的图片返回相对路径，可在 Entry 的 images 字段或模板中引用。

仅允许 jpeg/png/gif/webp（SVG 因 XSS 风险被禁）。 |


### x hub site skill

查询可用的 Skill 模板。Skill 是 AI 页面生成的模板，定义了页面类型的提示词（content）、

页面 schema（pageSchema）和条目 schema（entrySchema）。典型 Skill 包括日记、简历、作品集等。

创建 Page 前需要先选择一个 Skill。


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | 列出所有可用的 Skill 模板，返回 Skill ID、名称、描述和分类 |
| [x hub site skill info](#x-hub-site-skill-info) | 查看 Skill 详情，返回以下信息：
- content：AI 提示词，指导如何生成页面（提供给 AI 模型使用）
- schema：包含 pageSchema（页面配置）和 entrySchema（Entry 字段约束，含 required、systemFields、properties）
- exampleHtmlUrl：示例 HTML 地址，可作为 AI 生成页面的风格参考 |


### x hub site skill ls

列出所有可用的 Skill 模板，返回 Skill ID、名称、描述和分类


- **例子**:

列出所有可用的 Skill 模板

```sh
x hub site skill ls
```

以 JSON 格式列出所有 Skill 模板

```sh
x hub site skill ls --json
```

- **使用**:

```sh
x hub site skill ls
```

### x hub site skill info

查看 Skill 详情，返回以下信息：
- content：AI 提示词，指导如何生成页面（提供给 AI 模型使用）
- schema：包含 pageSchema（页面配置）和 entrySchema（Entry 字段约束，含 required、systemFields、properties）
- exampleHtmlUrl：示例 HTML 地址，可作为 AI 生成页面的风格参考


- **例子**:

查看 &lt;skillId&gt; Skill 的详情（含 AI 提示词和 Schema）

```sh
x hub site skill info <skillId>
```

- **使用**:

```sh
x hub site skill info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Skill ID（从 skill ls 获取） |


### x hub site create

创建 Page — 上传 AI 生成的 HTML/ZIP 模板文件并生成分享链接。

需要先通过 `x hub site skill ls/info` 选择一个 Skill 模板。

上传成功后返回 Page ID 和分享链接（shareUrl）。Page 创建后可通过 `site entry add` 追加数据。


- **例子**:

使用 Skill 模板创建 Page，上传模板文件

```sh
x hub site create --skill <skillId> --title <title> <file>
```

创建 Page 并附带 templateSchema

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **使用**:

```sh
x hub site create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 本地 HTML 或 ZIP 文件路径。单文件 HTML 直接上传，多文件需打包为 ZIP（需含 index.html）。最大 5MB。 |


### x hub site ls

列出当前用户的所有 Page，返回 ID、标题、Skill、分享链接和最后更新时间


- **例子**:

列出所有站点

```sh
x hub site ls
```

以 JSON 格式列出所有站点

```sh
x hub site ls --json
```

- **使用**:

```sh
x hub site ls|list
```

### x hub site info

查看站点详情，返回：
- 基本信息（ID、标题、Skill、分享链接）
- templateSchema：页面模板配置（创建时传入，无则不显示）
- entryCount：当前 Page 的 Entry 总数
- createdAt / updatedAt


- **例子**:

查看站点详情和 Entry 数量

```sh
x hub site info <siteId>
```

- **使用**:

```sh
x hub site info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 站点 ID（从 `x hub site ls` 获取） |


### x hub site rm

删除站点。软删除，分享链接将立即失效。此操作不可恢复。


- **例子**:

删除站点 &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

- **使用**:

```sh
x hub site rm|delete <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 站点 ID |


### x hub site template

管理 Page 的模板文件（HTML/CSS 等）。替换模板不会影响已追加的 Entry 数据。


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | 替换 Page 的模板文件（保留所有 Entry 数据）。可附带新的 templateSchema。

FormData 字段名即模板文件名（index.html、style.css 等），禁止包含路径分隔符。 |


### x hub site template update

替换 Page 的模板文件（保留所有 Entry 数据）。可附带新的 templateSchema。

FormData 字段名即模板文件名（index.html、style.css 等），禁止包含路径分隔符。


- **例子**:

替换站点模板，保留 Entry 数据

```sh
x hub site template update <siteId> <file>
```

替换模板并更新 templateSchema

```sh
x hub site template update --data <json> <siteId> <file>
```

- **使用**:

```sh
x hub site template update <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 站点 ID |
| `#2` | 新模板 HTML/ZIP 文件路径（index.html 必填）。最大 5MB。 |


### x hub site entry

管理 Page 的 Entry（增量数据条目）。每个 Entry 按 Skill 的 entrySchema 约定，

含技能核心字段（如 text、mood、images）和自定义字段；系统字段 entryId/createdAt/updatedAt 由服务端生成。


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | 为 Page 追加一条 Entry。通过 `--field key=value` 传入字段（可重复），

字段需符合 Skill 的 entrySchema。 |
| [x hub site entry ls](#x-hub-site-entry-ls) | 列出 Page 的所有 Entry（按 createdAt 倒序） |
| [x hub site entry update](#x-hub-site-entry-update) | 部分更新一条 Entry（合并到原记录）。系统字段（entryId/createdAt）不可覆盖，updatedAt 自动刷新。 |
| [x hub site entry rm](#x-hub-site-entry-rm) | 删除一条 Entry |


### x hub site entry add

为 Page 追加一条 Entry。通过 `--field key=value` 传入字段（可重复），

字段需符合 Skill 的 entrySchema。


- **例子**:

追加一条 text=hello 的 Entry

```sh
x hub site entry add <siteId> --field text=hello
```

追加一条含多字段的 Entry

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **使用**:

```sh
x hub site entry add|create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 站点 ID |


### x hub site entry ls

列出 Page 的所有 Entry（按 createdAt 倒序）


- **例子**:

列出站点所有 Entry

```sh
x hub site entry ls <siteId>
```

以 JSON 格式列出 Entry

```sh
x hub site entry ls --json <siteId>
```

- **使用**:

```sh
x hub site entry ls|list <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 站点 ID |


### x hub site entry update

部分更新一条 Entry（合并到原记录）。系统字段（entryId/createdAt）不可覆盖，updatedAt 自动刷新。


- **例子**:

更新指定 Entry 的 mood 字段

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **使用**:

```sh
x hub site entry update <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 站点 ID |
| `#2` | Entry ID |


### x hub site entry rm

删除一条 Entry


- **例子**:

删除指定 Entry

```sh
x hub site entry rm <siteId> <entryId>
```

- **使用**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 站点 ID |
| `#2` | Entry ID |


### x hub site media

管理 Page 的图片资源。上传的图片返回相对路径，可在 Entry 的 images 字段或模板中引用。

仅允许 jpeg/png/gif/webp（SVG 因 XSS 风险被禁）。


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | 上传一张图片到 Page，返回 imageId 和相对路径 |


### x hub site media upload

上传一张图片到 Page，返回 imageId 和相对路径


- **例子**:

上传图片并获取相对路径

```sh
x hub site media upload <siteId> <image>
```

- **使用**:

```sh
x hub site media upload|put <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 站点 ID |
| `#2` | 本地图片文件路径（jpeg/png/gif/webp），最大 5MB |
