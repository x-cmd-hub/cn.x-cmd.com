---
url: /mod/gl/repo-release.md
---
# x gl repo release

项目发行版本管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl repo release ls](#x-gl-repo-release-ls) | 罗列项目发行版本 |
| [x gl repo release create](#x-gl-repo-release-create) | 创建项目发行版本 |
| [x gl repo release info](#x-gl-repo-release-info) | 显示仓库的详细信息 |
| [x gl repo release edit](#x-gl-repo-release-edit) | 编辑发布信息 |
| [x gl repo release rm](#x-gl-repo-release-rm) | 删除仓库发布内容 |
| [x gl repo release attachment](#x-gl-repo-release-attachment) | 发布附件管理 |


### x gl repo release ls

罗列项目发行版本


- **使用**:

```sh
x gl repo release ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo release create

创建项目发行版本


- **例子**:

基于 v1.0.0 标签为 &lt;owner/repo&gt; 项目创建发行版本

```sh
x gl repo release create --repo <owner/repo> v1.0.0
```

- **使用**:

```sh
x gl repo release create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 创建版本的标签 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--ref` | commit SHA, tag 标签名, 分支名 |
| `--name` &lt;relese_name&gt; | 发行版本名称 (默认为标签名) |
| `--description` &lt;relese_desc(support markdown)&gt; | 发行版本描述 |
| `--milestones` &lt;str&gt; | 与版本关联的每个里程碑的标题 |
| `--assets_links` &lt;JSON str (stdin -)&gt; | 预置附件资源链接集合 JSON 对象 |
| `--released_at` &lt;ISO 8601&gt; | 发行时间 (默认为当前时间) |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo release info

显示仓库的详细信息


- **使用**:

```sh
x gl repo release info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 与发布关联的 Git 标记 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--include_html_description` | 如果为true，则响应包含发布描述的 HTML 呈现 Markdown |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo release edit

编辑发布信息


- **使用**:

```sh
x gl repo release edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 与发布关联的 Git 标记 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--name` | 发布名称 |
| `--description` | 发布的描述。您可以使用 Markdown |
| `--milestones` | 要与发布关联的每个里程碑的标题 |
| `--released_at` | 发布就绪的日期 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo release rm

删除仓库发布内容


- **使用**:

```sh
x gl repo release rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 与发布关联的 Git 标记 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--yes`, `-y` | 忽略删除提示拦截 |


### x gl repo release attachment

发布附件管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gl repo release attachment ls](#x-gl-repo-release-attachment-ls) | 列出仓库发布附件链接 |
| [x gl repo release attachment info](#x-gl-repo-release-attachment-info) | 显示发布附件的详细信息 |
| [x gl repo release attachment create](#x-gl-repo-release-attachment-create) | 创建仓库发布链接 |
| [x gl repo release attachment edit](#x-gl-repo-release-attachment-edit) | 编辑仓库发布附件链接信息 |
| [x gl repo release attachment rm](#x-gl-repo-release-attachment-rm) | 删除仓库发布附件链接 |
| [x gl repo release attachment upload](#x-gl-repo-release-attachment-upload) | 上传文件作为发行版本附件 |


### x gl repo release attachment ls

列出仓库发布附件链接


- **使用**:

```sh
x gl repo release attachment|asset ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tag_name` | 与发布关联的 Git 标记 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo release attachment info

显示发布附件的详细信息


- **使用**:

```sh
x gl repo release attachment|asset info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 链接的 ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tag_name` | 与发布关联的 Git 标记 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo release attachment create

创建仓库发布链接


- **使用**:

```sh
x gl repo release attachment|asset create [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tag_name` | 与发布关联的 Git 标记 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--name` | 链接的名称。链接名称在版本中必须是唯一的 |
| `--url` | 链接的 URL |
| `--filepath` | 直接资产链接的可选路径 |
| `--link_type` | 链接的类型 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo release attachment edit

编辑仓库发布附件链接信息


- **使用**:

```sh
x gl repo release attachment|asset edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 链接的 ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tag_name` | 与发布关联的 Git 标记 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--name` | 链接的名称。链接名称在版本中必须是唯一的 |
| `--url` | 链接的 URL |
| `--filepath` | 直接资产链接的可选路径 |
| `--link_type` | 链接的类型 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo release attachment rm

删除仓库发布附件链接


- **使用**:

```sh
x gl repo release attachment|asset rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 链接的 ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--tag_name` | 与发布关联的 Git 标记 |
| `--yes`, `-y` | 忽略删除提示拦截 |


### x gl repo release attachment upload

上传文件作为发行版本附件


- **例子**:

上传 &lt;file_path&gt; 文件作为 &lt;owner/repo&gt; 项目中 &lt;tag&gt; 发行版本标签的附件资源

```sh
x gl repo release attachment upload --repo|-r <owner/repo> --tag_name <tag> <file_path>
```

- **使用**:

```sh
x gl repo release attachment|asset upload [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标上传附件文件路径 (stdin -) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--tag_name` &lt;tag&gt; | 版本关联的 Git 标签 |
| `--name` &lt;link_name&gt; | 附件链接的名称 (默认: 文件名) |
| `--filepath` &lt;path&gt; | 资源链接路径(默认: /文件名) |
| `--link_type` &lt;type&gt; | 链接类型 |
