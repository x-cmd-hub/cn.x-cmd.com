---
url: /mod/gl/repo-label.md
---
# x gl repo label

仓库标签管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | 列出仓库的标签 |
| [x gl repo label create](#x-gl-repo-label-create) | 创建仓库的标签 |
| [x gl repo label get](#x-gl-repo-label-get) | 获取单个标签 |
| [x gl repo label rm](#x-gl-repo-label-rm) | 删除标签 |


### x gl repo label ls

列出仓库的标签


- **使用**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--with_counts` |  | 是否包括发出和合并请求计数 |
| `--include_ancestor_groups` |  | 返回与搜索条件匹配的标签列表 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--search` | 用于筛选标签的关键字 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo label create

创建仓库的标签


- **使用**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标签的名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--color` | 以 6 位十六进制表示法给出的标签颜色，带有前导 # 符号 |
| `--description` | 标签的说明 |
| `--priority` | 标签的优先级。必须大于或等于零或 null 才能删除优先级 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo label get

获取单个标签


- **使用**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | 返回与搜索条件匹配的标签列表 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--label_id` | 项目标签的 ID 或标题 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo label rm

删除标签


- **使用**:

```sh
x gl repo label rm [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--label_id` | 项目标签的 ID 或标题 |
| `--yes`, `-y` | 忽略删除提示拦截 |
