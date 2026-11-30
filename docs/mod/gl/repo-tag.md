---
url: /mod/gl/repo-tag.md
---
# x gl repo tag

仓库标记管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl repo tag ls](#x-gl-repo-tag-ls) | 列出仓库标记 |
| [x gl repo tag info](#x-gl-repo-tag-info) | 显示仓库标记信息 |
| [x gl repo tag create](#x-gl-repo-tag-create) | 创建仓库标记 |
| [x gl repo tag rm](#x-gl-repo-tag-rm) | 删除仓库标记 |


### x gl repo tag ls

列出仓库标记


- **使用**:

```sh
x gl repo tag ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--order_by` | 返回按名称或更新字段排序的标记。默认值已更新 |
| `--sort` | 返回按 asc(升序) 或 desc(降序) 排序的标记。默认值为 desc(降序) |
| `--include_html_description` | 返回与搜索条件匹配的标记列表 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo tag info

显示仓库标记信息


- **使用**:

```sh
x gl repo tag info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标记的名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo tag create

创建仓库标记


- **使用**:

```sh
x gl repo tag create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标记的名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--ref` | 使用提交 SHA、另一个标签名称或分支名称创建标记 |
| `--message` | 创建带批注的标记 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo tag rm

删除仓库标记


- **使用**:

```sh
x gl repo tag rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标记的名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--yes`, `-y` | 忽略删除提示拦截 |
