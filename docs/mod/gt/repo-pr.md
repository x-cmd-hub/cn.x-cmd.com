---
url: /mod/gt/repo-pr.md
---
# x gt repo pr

仓库 pull request 管理

## 例子

罗列出状态为开启的 pull request 列表

```sh
x gt repo pr ls --repo <owner/repo>
```

审查通过, 测试通过, 扁平化合并 &lt;pr_number&gt; pull request 于 &lt;owner/repo&gt;

```sh
x gt repo pr assign review --repo <owner/repo> <pr_number>
x gt repo pr tester test --repo <owner/repo> <pr_number>
x gt repo pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo pr set](#x-gt-repo-pr-set) | 设置仓库 pull request 的审查员和测试员的配置 |
| [x gt repo pr ls](#x-gt-repo-pr-ls) | 罗列仓库 pull requests |
| [x gt repo pr create](#x-gt-repo-pr-create) | 创建仓库 pull request |
| [x gt repo pr edit](#x-gt-repo-pr-edit) | 修改仓库 pull request |
| [x gt repo pr info](#x-gt-repo-pr-info) | 输出仓库 pull request 信息 |
| [x gt repo pr log](#x-gt-repo-pr-log) | 罗列 pull request 日志 |
| [x gt repo pr commit](#x-gt-repo-pr-commit) | 罗列 pull request 提交信息 |
| [x gt repo pr web](#x-gt-repo-pr-web) | 开启 pull request 在浏览器 |
| [x gt repo pr merge](#x-gt-repo-pr-merge) | 合并 pull request |
| [x gt repo pr assign](#x-gt-repo-pr-assign) | pull request 审查管理 |
| [x gt repo pr tester](#x-gt-repo-pr-tester) | pull request 测试管理 |


### x gt repo pr set

设置仓库 pull request 的审查员和测试员的配置


- **例子**:

设置 x-foo 和 x-bar 作为 &lt;owner/repo&gt; 仓库的审查员和测试员

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **使用**:

```sh
x gt repo pr set [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 审查员用户名列表 |
| `--testers` &lt;userlist(separator ,)&gt; | 测试员用户名列表 |
| `--assignees_number` &lt;num&gt; | 审查员数量 |
| `--testers_number` &lt;num&gt; | 测试员数量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr ls

罗列仓库 pull requests


- **使用**:

```sh
x gt repo pr ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--state` &lt;open,merged,closed,all&gt; | pull request 状态 |
| `--head` &lt;branch&gt; | 源分支 |
| `--base` &lt;branch&gt; | 提交目标分支的名称 |
| `--since` &lt;ISO 8601&gt; | 起始的更新时间 |
| `--sort` &lt;created,updated...&gt; | 排序方式 |
| `--direction` &lt;desc,asc&gt; | 排序方向 |
| `--milestone_number` &lt;id&gt; | 里程碑序号(id) |
| `--labels` &lt;labels(separator ,)&gt; | 标签过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr create

创建仓库 pull request


- **使用**:

```sh
x gt repo pr create [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--title` &lt;title&gt; | pull request 标题 |
| `--head` &lt;branch&gt; | 源分支 |
| `--base` &lt;branch&gt; | 提交目标分支的名称 |
| `--body` &lt;content&gt; | pull request 内容 |
| `--milestone_number` &lt;id&gt; | 里程碑序号(id) |
| `--labels` &lt;labels(separator ,)&gt; | 标签 |
| `--issue` &lt;issue_id&gt; | 关联 issue 编号 |
| `--assignees` &lt;userlist(separator ,)&gt; | 审查员用户名列表 |
| `--testers` &lt;userlist(separator ,)&gt; | 测试员用户名列表 |
| `--assignees_number` &lt;num&gt; | 审查员数量 |
| `--testers_number` &lt;num&gt; | 测试员数量 |
| `--close_related_issue` | 合并PR后关闭关联issue |
| `--prune_source_branch` | 合并PR后是否删除源分支 |
| `--draft` | 设置为草稿 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr edit

修改仓库 pull request


- **使用**:

```sh
x gt repo pr edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--state` &lt;open,closed&gt; | pull request 状态 |
| `--title` &lt;title&gt; | pull request 标题 |
| `--body` &lt;content&gt; | pull request 内容 |
| `--milestone_number` &lt;id&gt; | 里程碑序号(id) |
| `--labels` &lt;labels(separator ,)&gt; | 标签 |
| `--assignees_number` &lt;num&gt; | 审查员数量 |
| `--testers_number` &lt;num&gt; | 测试员数量 |
| `--draft` | 设置为草稿 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr info

输出仓库 pull request 信息


- **使用**:

```sh
x gt repo pr info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr log

罗列 pull request 日志


- **使用**:

```sh
x gt repo pr log [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--sort` &lt;desc,asc...&gt; | 排序方式 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr commit

罗列 pull request 提交信息


- **使用**:

```sh
x gt repo pr commit [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt repo pr web

开启 pull request 在浏览器


- **使用**:

```sh
x gt repo pr web [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x gt repo pr merge

合并 pull request


- **使用**:

```sh
x gt repo pr merge [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | 合并方式 |
| `--title` &lt;merge_title&gt; | 合并标题 |
| `--description` &lt;desc&gt; | 合并描述 |
| `--prune_source_branch` | 删除源分支 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr assign

pull request 审查管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt repo pr assign add](#x-gt-repo-pr-assign-add) | 添加审查员 |
| [x gt repo pr assign rm](#x-gt-repo-pr-assign-rm) | 移除审查员 |
| [x gt repo pr assign reset](#x-gt-repo-pr-assign-reset) | 重置审查员 |
| [x gt repo pr assign review](#x-gt-repo-pr-assign-review) | 处理审核通过 |


### x gt repo pr assign add

添加审查员


- **使用**:

```sh
x gt repo pr assign add [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 审查员用户名列表 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr assign rm

移除审查员


- **使用**:

```sh
x gt repo pr assign rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 审查员用户名列表 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr assign reset

重置审查员


- **使用**:

```sh
x gt repo pr assign reset [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--reset_all` | 重置所有 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr assign review

处理审核通过


- **使用**:

```sh
x gt repo pr assign review [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--force` | 强制 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr tester

pull request 测试管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt repo pr tester add](#x-gt-repo-pr-tester-add) | 添加测试员 |
| [x gt repo pr tester rm](#x-gt-repo-pr-tester-rm) | 移除测试员 |
| [x gt repo pr tester reset](#x-gt-repo-pr-tester-reset) | 重置测试员 |
| [x gt repo pr tester test](#x-gt-repo-pr-tester-test) | 处理测试通过 |


### x gt repo pr tester add

添加测试员


- **使用**:

```sh
x gt repo pr tester add [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | 测试员用户名列表 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr tester rm

移除测试员


- **使用**:

```sh
x gt repo pr tester rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | 测试员用户名列表 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr tester reset

重置测试员


- **使用**:

```sh
x gt repo pr tester reset [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--reset_all` | 重置所有 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo pr tester test

处理测试通过


- **使用**:

```sh
x gt repo pr tester test [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--force` | 强制 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
