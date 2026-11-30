---
url: /mod/gt/repo-issue.md
---
# x gt repo issue

仓库 issue 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo issue ls](#x-gt-repo-issue-ls) | 罗列仓库所有 issue |
| [x gt repo issue info](#x-gt-repo-issue-info) | 输出仓库 issue 详细信息 |
| [x gt repo issue log](#x-gt-repo-issue-log) | 罗列仓库 issue 的日志 |
| [x gt repo issue comment](#x-gt-repo-issue-comment) | issue 评论管理 |


### x gt repo issue ls

罗列仓库所有 issue


- **使用**:

```sh
x gt repo issue ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--direction` &lt;desc,asc&gt; | 排序方向 |
| `--sort` &lt;created,updated&gt; | 排序方式 |
| `--state` &lt;all,...&gt; | issue 状态 |
| `--labels` &lt;labels(separator ,)&gt; | 标签过滤 |
| `--assignee` &lt;username&gt; | 负责人 |
| `--creator` &lt;username&gt; | 创建者 |
| `--program` &lt;project_name&gt; | 所属项目名称 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo issue info

输出仓库 issue 详细信息


- **使用**:

```sh
x gt repo issue info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号(区分大小写，无需添加 # 号) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo issue log

罗列仓库 issue 的日志


- **使用**:

```sh
x gt repo issue log [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号(区分大小写，无需添加 # 号) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--sort` &lt;desc,asc&gt; | 排序方向 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo issue comment

issue 评论管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt repo issue comment ls](#x-gt-repo-issue-comment-ls) | 罗列 issue 评论 |
| [x gt repo issue comment create](#x-gt-repo-issue-comment-create) | 创建 issue 评论 |
| [x gt repo issue comment edit](#x-gt-repo-issue-comment-edit) | 修改 issue 评论 |
| [x gt repo issue comment rm](#x-gt-repo-issue-comment-rm) | 删除 issue 评论 |


### x gt repo issue comment ls

罗列 issue 评论


- **使用**:

```sh
x gt repo issue comment ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号(区分大小写，无需添加 # 号) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--since` &lt;ISO 8601&gt; | 返回自该时间之后数据 |
| `--order` &lt;asc,desc&gt; | 排序方向 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo issue comment create

创建 issue 评论


- **使用**:

```sh
x gt repo issue comment create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号(区分大小写，无需添加 # 号) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--body` &lt;body&gt; | 评论内容 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo issue comment edit

修改 issue 评论


- **使用**:

```sh
x gt repo issue comment edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号(区分大小写，无需添加 # 号) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--body` &lt;body&gt; | 评论内容 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo issue comment rm

删除 issue 评论


- **使用**:

```sh
x gt repo issue comment rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号(区分大小写，无需添加 # 号) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
