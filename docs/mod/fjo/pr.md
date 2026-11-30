---
url: /mod/fjo/pr.md
---
# x fjo pr

仓库 pull request 管理

## 例子

罗列出状态为开启的 pull request 列表

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

在 x-cmd/x-cmd 仓库创建一个标题为 "The bug is fixed" 的 pull request

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x fjo pr ls](#x-fjo-pr-ls) | 罗列仓库 pull requests |
| [x fjo pr create](#x-fjo-pr-create) | 创建仓库 pull request |
| [x fjo pr edit](#x-fjo-pr-edit) | 修改仓库 pull request |
| [x fjo pr info](#x-fjo-pr-info) | 输出仓库 pull request 信息 |
| [x fjo pr merge](#x-fjo-pr-merge) | 合并 pull request |
| [x fjo pr view](#x-fjo-pr-view) | 使用浏览器打开 pull request |


### x fjo pr ls

罗列仓库 pull requests


- **例子**:

罗列出状态为开启的 pull request 列表

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **使用**:

```sh
x fjo pr ls [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | 根据状态过滤 pull request |
| `--sort` &lt;way&gt; |  | 排序方式 |
| `--labels` &lt;labels&gt; |  | issue 标签 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--page` &lt;num&gt; | 目标页码 |
| `--limit` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x fjo pr create

创建仓库 pull request


- **例子**:

在 x-cmd/x-cmd 仓库创建一个标题为 "The bug is fixed" 的 pull request

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **使用**:

```sh
x fjo pr create [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--title` &lt;title&gt; | pull request 标题 |
| `--head` &lt;branch&gt; | 源分支 |
| `--base` &lt;branch&gt; | 提交目标分支的名称 |
| `--body` &lt;content&gt; | pull request 内容 |
| `--due_date` &lt;timestamp&gt; | 截止日期 |
| `--assignee` &lt;assignee&gt; | 负责此拉取请求的用户 |
| `--assignees` &lt;array&gt; | 负责此拉取请求的用户 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--labels` &lt;labels&gt; | 标签 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x fjo pr edit

修改仓库 pull request


- **使用**:

```sh
x fjo pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | pull request 状态 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--title` &lt;title&gt; | pull request 标题 |
| `--base` &lt;branch&gt; | 提交目标分支的名称 |
| `--body` &lt;content&gt; | pull request 内容 |
| `--due_date` &lt;timestamp&gt; | 截止日期 |
| `--unset_due_date` | 不设定截止日期 |
| `--assignee` &lt;assignee&gt; | 负责此拉取请求的用户 |
| `--assignees` &lt;array&gt; | 负责此拉取请求的用户 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--labels` &lt;labels&gt; | 标签 |
| `--allow_maintainer_edit` | 允许维护者编辑 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x fjo pr info

输出仓库 pull request 信息


- **使用**:

```sh
x fjo pr info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x fjo pr merge

合并 pull request


- **例子**:

扁平化合并 &lt;pr_number&gt; pull request 于 &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **使用**:

```sh
x fjo pr merge [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | 合并的方式 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--MergeCommitID` &lt;string&gt; | 合并提交ID |
| `--MergeMessageField` &lt;string&gt; | 合并消息字段 |
| `--MergeTitleField` &lt;string&gt; | 合并标题字段 |
| `--head_commit_id` &lt;string&gt; | 提交头 ID |
| `--force_merge` | 强制合并 |
| `--delete_branch_after_merge` | 合并后删除分支 |
| `--merge_when_checks_succeed` | 检查成功时合并 |


### x fjo pr view

使用浏览器打开 pull request


- **使用**:

```sh
x fjo pr view <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |
