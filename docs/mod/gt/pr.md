---
url: /mod/gt/pr.md
---
# x gt pr

Pull Request 管理

## 例子

罗列出状态为开启的pull quest列表

```sh
x gt pr ls --repo <owner/repo>
```

审查通过, 测试通过, 扁平化合并 &lt;pr_number&gt; pull request 于 &lt;owner/repo&gt;

```sh
x gt pr assign review --repo <owner/repo> <pr_number>
x gt pr tester test --repo <owner/repo> <pr_number>
x gt pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt pr set](#x-gt-pr-set) | 设置仓库 pull request 的审查员和测试员的配置 |
| [x gt pr ls](#x-gt-pr-ls) | 罗列仓库 pull request |
| [x gt pr create](#x-gt-pr-create) | 创建仓库 pull request |
| [x gt pr edit](#x-gt-pr-edit) | 修改仓库 pull request |
| [x gt pr info](#x-gt-pr-info) | 输出仓库 pull request 信息 |
| [x gt pr log](#x-gt-pr-log) | 罗列 pull request 日志 |
| [x gt pr commit](#x-gt-pr-commit) | 罗列 pull request 提交信息 |
| [x gt pr browse](#x-gt-pr-browse) | 开启 pull request 在浏览器 |
| [x gt pr merge](#x-gt-pr-merge) | 合并 pull request |
| [x gt pr assign](#x-gt-pr-assign) | 仓库 pull request 审查管理 |
| [x gt pr tester](#x-gt-pr-tester) | 仓库 pull request 测试管理 |


### x gt pr set

设置仓库 pull request 的审查员和测试员的配置


- **例子**:

设置 x-foo 和 x-bar 作为 &lt;owner/repo&gt; 仓库的审查员和测试员

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **使用**:

```sh
x gt pr set [FLAGS]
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


### x gt pr ls

罗列仓库 pull request


- **使用**:

```sh
x gt pr ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--state` &lt;open,merged,closed,all&gt; | pr 状态 |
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
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt pr create

创建仓库 pull request


- **使用**:

```sh
x gt pr create [FLAGS]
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
| `--squash` | 使用扁平化 Squash 合并PR |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt pr edit

修改仓库 pull request


- **使用**:

```sh
x gt pr edit|ed [FLAGS] <#1>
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
| `--squash` | 使用扁平化 Squash 合并PR |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt pr info

输出仓库 pull request 信息


- **使用**:

```sh
x gt pr info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr log

罗列 pull request 日志


- **使用**:

```sh
x gt pr log <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr commit

罗列 pull request 提交信息


- **使用**:

```sh
x gt pr commit <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr browse

开启 pull request 在浏览器


- **使用**:

```sh
x gt pr browse|b <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr merge

合并 pull request


- **使用**:

```sh
x gt pr merge [FLAGS] <#1>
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


### x gt pr assign

仓库 pull request 审查管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt pr assign add](#x-gt-pr-assign-add) | 添加审查员 |
| [x gt pr assign rm](#x-gt-pr-assign-rm) | 移除审查员 |
| [x gt pr assign reset](#x-gt-pr-assign-reset) | 重置审查员 |
| [x gt pr assign review](#x-gt-pr-assign-review) | 处理审核通过 |


### x gt pr assign add

添加审查员


- **使用**:

```sh
x gt pr assign add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr assign rm

移除审查员


- **使用**:

```sh
x gt pr assign rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr assign reset

重置审查员


- **使用**:

```sh
x gt pr assign reset <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr assign review

处理审核通过


- **使用**:

```sh
x gt pr assign review <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr tester

仓库 pull request 测试管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt pr tester add](#x-gt-pr-tester-add) | 添加测试员 |
| [x gt pr tester rm](#x-gt-pr-tester-rm) | 移除测试员 |
| [x gt pr tester reset](#x-gt-pr-tester-reset) | 重置测试员 |
| [x gt pr tester test](#x-gt-pr-tester-test) | 处理测试通过 |


### x gt pr tester add

添加测试员


- **使用**:

```sh
x gt pr tester add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr tester rm

移除测试员


- **使用**:

```sh
x gt pr tester rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr tester reset

重置测试员


- **使用**:

```sh
x gt pr tester reset <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gt pr tester test

处理测试通过


- **使用**:

```sh
x gt pr tester test <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |
