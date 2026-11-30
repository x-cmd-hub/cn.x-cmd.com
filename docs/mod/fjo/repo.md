---
url: /mod/fjo/repo.md
---
# x fjo repo

仓库管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x fjo repo ls](#x-fjo-repo-ls) | 交互式表格显示所属地址仓库 |
| [x fjo repo ll](#x-fjo-repo-ll) | 终端表格显示所属地址仓库 |
| [x fjo repo info](#x-fjo-repo-info) | 输出仓库信息 |
| [x fjo repo cl](#x-fjo-repo-cl) | 克隆仓库 |
| [x fjo repo create](#x-fjo-repo-create) | 创建仓库 |
| [x fjo repo edit](#x-fjo-repo-edit) | 修改仓库信息 |
| [x fjo repo tag](#x-fjo-repo-tag) | 罗列仓库标签列表 |
| [x fjo repo team](#x-fjo-repo-team) | 仓库团队管理 |
| [x fjo repo rm](#x-fjo-repo-rm) | 删除仓库 |
| [x fjo repo collaborator](#x-fjo-repo-collaborator) | 仓库成员管理 |
| [x fjo repo branch](#x-fjo-repo-branch) | 仓库分支管理 |
| [x fjo repo pr](#x-fjo-repo-pr) | 仓库 pull request 管理 |
| [x fjo repo hook](#x-fjo-repo-hook) | 仓库钩子管理 |
| [x fjo repo release](#x-fjo-repo-release) | 仓库发布管理 |


### x fjo repo ls

交互式表格显示所属地址仓库



`x fjo repo ls` 是一个多命令复合命令, 旨在方便快速使用
* `x fjo user repo ls`
* `x fjo org repo ls`



如果你需要更多控制指令, 请使用他们


- **例子**:

罗列输出当前用户仓库

```sh
x fjo repo ls
```

使用交互式 UI, 列出组织的仓库

```sh
x fjo repo ls <org_path>
```

- **使用**:

```sh
x fjo repo ls
```

### x fjo repo ll

终端表格显示所属地址仓库


- **使用**:

```sh
x fjo repo ll
```

### x fjo repo info

输出仓库信息


- **使用**:

```sh
x fjo repo info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x fjo repo cl

克隆仓库


- **使用**:

```sh
x fjo repo cl|clone <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x fjo repo create

创建仓库



`x fjo repo create` 是一个多命令复合命令, 旨在方便快速使用
* `x fjo user repo create`
* `x fjo org repo create`

如果你需要更多控制指令或者编写脚本, 请使用他们


- **例子**:

创建一个名为 x-cmd 的公开仓库

```sh
x fjo repo create --access public x-cmd
```

- **使用**:

```sh
x fjo repo create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x fjo repo edit

修改仓库信息


- **例子**:

把 x-cmd 仓库改为私人仓库

```sh
x fjo repo edit --access private user/x-cmd
```

把 x-cmd 仓库重命名为 myrepo

```sh
x fjo repo edit --name myrepo user/x-cmd
```

- **使用**:

```sh
x fjo repo edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x fjo repo tag

罗列仓库标签列表


- **使用**:

```sh
x fjo repo tag
```

### x fjo repo team

仓库团队管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo repo team ls](#x-fjo-repo-team-ls) | 罗列仓库团队列表 |
| [x fjo repo team add](#x-fjo-repo-team-add) | 将团队添加到仓库 |
| [x fjo repo team rm](#x-fjo-repo-team-rm) | 从仓库中移除团队 |


### x fjo repo team ls

罗列仓库团队列表


- **使用**:

```sh
x fjo repo team ls
```

### x fjo repo team add

将团队添加到仓库


- **例子**:

将团队添加到 &lt;repo&gt; 仓库

```sh
x fjo repo team add --repo <owner/repo> --team <team_name>
```

- **使用**:

```sh
x fjo repo team add
```

### x fjo repo team rm

从仓库中移除团队


- **例子**:

从存储库 &lt;repo&gt; 中移除团队

```sh
x fjo repo team rm --repo <owner/repo> --team <team_name>
```

- **使用**:

```sh
x fjo repo team rm
```

### x fjo repo rm

删除仓库


- **使用**:

```sh
x fjo repo rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x fjo repo collaborator

仓库成员管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo repo collaborator ls](#x-fjo-repo-collaborator-ls) | 交互式表格罗列仓库成员 |
| [x fjo repo collaborator ll](#x-fjo-repo-collaborator-ll) | 终端表格罗列仓库成员 |
| [x fjo repo collaborator add](#x-fjo-repo-collaborator-add) | 添加仓库成员 |
| [x fjo repo collaborator edit](#x-fjo-repo-collaborator-edit) | 修改仓库成员权限 |
| [x fjo repo collaborator rm](#x-fjo-repo-collaborator-rm) | 移除仓库成员 |


### x fjo repo collaborator ls

交互式表格罗列仓库成员


- **例子**:

以交互式 UI 格式罗列仓库 &lt;owner&gt;/&lt;repo&gt; 的成员

```sh
x fjo repo collaborator ls --repo <owner>/<repo>
```

- **使用**:

```sh
x fjo repo collaborator|c ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--page` &lt;num&gt; | 目标页码 |
| `--limit` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x fjo repo collaborator ll

终端表格罗列仓库成员


- **例子**:

终端表格罗列仓库 &lt;owner&gt;/&lt;repo&gt; 的成员

```sh
x fjo repo collaborator ll --repo <owner>/<repo>
```

- **使用**:

```sh
x fjo repo collaborator|c ll [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--page` &lt;num&gt; | 目标页码 |
| `--limit` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x fjo repo collaborator add

添加仓库成员


- **例子**:

添加 &lt;user&gt; 成员到 &lt;org&gt;/&lt;repo&gt; 之中. 并赋予推送 &lt;push&gt; 权限

```sh
x fjo repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **使用**:

```sh
x fjo repo collaborator|c add <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |
| `#n` |  |


### x fjo repo collaborator edit

修改仓库成员权限


- **使用**:

```sh
x fjo repo collaborator|c edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x fjo repo collaborator rm

移除仓库成员


- **使用**:

```sh
x fjo repo collaborator|c rm <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |
| `#n` |  |


### x fjo repo branch

仓库分支管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo repo branch ls](#x-fjo-repo-branch-ls) | 交互式表格显示仓库分支 |
| [x fjo repo branch ll](#x-fjo-repo-branch-ll) | 终端表格显示仓库分支 |
| [x fjo repo branch info](#x-fjo-repo-branch-info) | 输出仓库分支详细信息 |
| [x fjo repo branch create](#x-fjo-repo-branch-create) | 创建仓库分支 |
| [x fjo repo branch default](#x-fjo-repo-branch-default) | 设置仓库默认分支 |


### x fjo repo branch ls

交互式表格显示仓库分支


- **例子**:

用交互式 UI, 列出 x-cmd/x-cmd 仓库所有的分支

```sh
x fjo repo branch ls -r x-cmd/x-cmd
```

- **使用**:

```sh
x fjo repo branch ls
```

### x fjo repo branch ll

终端表格显示仓库分支


- **例子**:

用终端表格, 列出 x-cmd/x-cmd 仓库所有的分支

```sh
x fjo repo branch ll -r x-cmd/x-cmd
```

- **使用**:

```sh
x fjo repo branch ll
```

### x fjo repo branch info

输出仓库分支详细信息


- **例子**:

列出 x-cmd/x-cmd 仓库 main 分支的详细信息

```sh
x fjo repo branch info --repo x-cmd/x-cmd main
```

- **使用**:

```sh
x fjo repo branch info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


### x fjo repo branch create

创建仓库分支


- **使用**:

```sh
x fjo repo branch create
```

### x fjo repo branch default

设置仓库默认分支


- **使用**:

```sh
x fjo repo branch default <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


### x fjo repo pr

仓库 pull request 管理


- **例子**:

罗列出状态为开启的 pull request 列表

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

在 x-cmd/x-cmd 仓库创建一个标题为 "The bug is fixed" 的 pull request

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo repo pr ls](#x-fjo-repo-pr-ls) | 罗列仓库 pull requests |
| [x fjo repo pr create](#x-fjo-repo-pr-create) | 创建仓库 pull request |
| [x fjo repo pr edit](#x-fjo-repo-pr-edit) | 修改仓库 pull request |
| [x fjo repo pr info](#x-fjo-repo-pr-info) | 输出仓库 pull request 信息 |
| [x fjo repo pr merge](#x-fjo-repo-pr-merge) | 合并 pull request |
| [x fjo repo pr view](#x-fjo-repo-pr-view) | 使用浏览器打开 pull request |


### x fjo repo pr ls

罗列仓库 pull requests


- **例子**:

罗列出状态为开启的 pull request 列表

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **使用**:

```sh
x fjo repo pr ls [OPTIONS] [FLAGS]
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


### x fjo repo pr create

创建仓库 pull request


- **例子**:

在 x-cmd/x-cmd 仓库创建一个标题为 "The bug is fixed" 的 pull request

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **使用**:

```sh
x fjo repo pr create [FLAGS]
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


### x fjo repo pr edit

修改仓库 pull request


- **使用**:

```sh
x fjo repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr info

输出仓库 pull request 信息


- **使用**:

```sh
x fjo repo pr info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x fjo repo pr merge

合并 pull request


- **例子**:

扁平化合并 &lt;pr_number&gt; pull request 于 &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **使用**:

```sh
x fjo repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr view

使用浏览器打开 pull request


- **使用**:

```sh
x fjo repo pr view <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x fjo repo hook

仓库钩子管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo repo hook ls](#x-fjo-repo-hook-ls) | 罗列仓库钩子 |
| [x fjo repo hook create](#x-fjo-repo-hook-create) | 创建仓库钩子 |
| [x fjo repo hook edit](#x-fjo-repo-hook-edit) | 修改仓库钩子 |
| [x fjo repo hook info](#x-fjo-repo-hook-info) | 输出仓库钩子信息 |
| [x fjo repo hook rm](#x-fjo-repo-hook-rm) | 删除仓库钩子 |


### x fjo repo hook ls

罗列仓库钩子


- **使用**:

```sh
x fjo repo hook ls
```

### x fjo repo hook create

创建仓库钩子


- **使用**:

```sh
x fjo repo hook create [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | 请求参考传递类型 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--url` &lt;url&gt; | 钩子触发的远程 URL |
| `--type` &lt;type&gt; | 钩子的类型 |
| `--events` &lt;events(separator ,)&gt; | 触发钩子的事件 |
| `--branch_filter` &lt;string&gt; | 分支过滤 |
| `--authorization_header` &lt;string&gt; | 授权标头 |
| `--active` | 在触发 Webhook 时发送通知 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x fjo repo hook edit

修改仓库钩子


- **使用**:

```sh
x fjo repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子 ID |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | 请求参考传递类型 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--url` &lt;url&gt; | 钩子触发的远程 URL |
| `--events` &lt;events(separator ,)&gt; | 触发钩子的事件 |
| `--branch_filter` &lt;string&gt; | 分支过滤 |
| `--authorization_header` &lt;string&gt; | 授权标头 |
| `--active` | 在触发 Webhook 时发送通知 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x fjo repo hook info

输出仓库钩子信息


- **使用**:

```sh
x fjo repo hook info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子 ID |


### x fjo repo hook rm

删除仓库钩子


- **使用**:

```sh
x fjo repo hook rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子 ID |


### x fjo repo release

仓库发布管理


- **例子**:

列出 x-cmd/x-cmd 所有的发布版本

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

在 x-cmd/x-cmd 仓库中为 v0.0.1 标签创建发行版本

```sh
x fjo repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

上传 &lt;file_path&gt; 文件作为 &lt;owner/repo&gt; 仓库中 &lt;releaese_id&gt; 发行版本的附件资源

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo repo release ls](#x-fjo-repo-release-ls) | 罗列仓库所有发行版本 |
| [x fjo repo release create](#x-fjo-repo-release-create) | 创建仓库发行版本 |
| [x fjo repo release rm](#x-fjo-repo-release-rm) | 删除仓库发行版本 |
| [x fjo repo release edit](#x-fjo-repo-release-edit) | 编辑仓库发行版本信息 |
| [x fjo repo release info](#x-fjo-repo-release-info) | 查看仓库发行版本信息 |
| [x fjo repo release latest](#x-fjo-repo-release-latest) | 获取仓库最新的发行版本 |
| [x fjo repo release attachment](#x-fjo-repo-release-attachment) | 仓库发行附件资源管理 |


### x fjo repo release ls

罗列仓库所有发行版本


- **例子**:

列出 x-cmd/x-cmd 所有的发布版本

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

- **使用**:

```sh
x fjo repo release ls
```

### x fjo repo release create

创建仓库发行版本


- **例子**:

为 v0.0.1 标签创建发行版本

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v0.0.1
```

在 x-cmd/x-cmd 仓库的 test 分支上，发布 v1.1.0 版本，并添加描述信息 "# v1.1.0"

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **使用**:

```sh
x fjo repo release create [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--tag` &lt;tag_name&gt; | 目标标签名称 |
| `--name` &lt;release_name&gt; | 发行名称 |
| `--body` &lt;release_desc&gt; | 发行描述 |
| `--target_commitish` &lt;target_commitish&gt; | 发行的分支 |
| `--draft` | 是否为草稿 |
| `--prerelease` | 是否为预发版本 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x fjo repo release rm

删除仓库发行版本


- **例子**:

删除 x-cmd/x-cmd 仓库中 ID 为 &lt;release_id&gt; 的发行版本

```sh
x fjo repo release rm -r x-cmd/x-cmd <release_id>
```

- **使用**:

```sh
x fjo repo release rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发布 ID |


### x fjo repo release edit

编辑仓库发行版本信息


- **例子**:

将 ID 为 &lt;release_id&gt; 的版本修改为预发版本

```sh
x fjo repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **使用**:

```sh
x fjo repo release edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发布 ID |


### x fjo repo release info

查看仓库发行版本信息


- **例子**:

查看 x-cmd/x-cmd 仓库中 ID 为 &lt;release_id&gt; 的版本的信息

```sh
x fjo repo release info -r x-cmd/x-cmd <release_id>
```

- **使用**:

```sh
x fjo repo release info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发布 ID |


### x fjo repo release latest

获取仓库最新的发行版本


- **例子**:

查看 x-cmd/x-cmd 仓库最新发布的版本信息

```sh
x fjo repo release latest -r x-cmd/x-cmd
```

- **使用**:

```sh
x fjo repo release latest
```

### x fjo repo release attachment

仓库发行附件资源管理


- **例子**:

罗列 &lt;owner/repo&gt; 仓库中 ID 为 &lt;releaese_id&gt; 的发行版本中的所有附件资源

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

上传 &lt;file_path&gt; 文件作为 &lt;owner/repo&gt; 仓库中 &lt;releaese_id&gt; 发行版本的附件资源

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

下载 &lt;owner/repo&gt; 仓库中 ID 为 &lt;release_id&gt; 的发布版本的全部附件

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo repo release attachment ls](#x-fjo-repo-release-attachment-ls) | 罗列仓库附件资源 |
| [x fjo repo release attachment info](#x-fjo-repo-release-attachment-info) | 获取仓库附件资源详细信息 |
| [x fjo repo release attachment upload](#x-fjo-repo-release-attachment-upload) | 上传仓库附件资源 |
| [x fjo repo release attachment edit](#x-fjo-repo-release-attachment-edit) | 修改仓库附件资源信息 |
| [x fjo repo release attachment rm](#x-fjo-repo-release-attachment-rm) | 删除仓库附件资源 |
| [x fjo repo release attachment download](#x-fjo-repo-release-attachment-download) | 下载指定的仓库附件资源 |
| [x fjo repo release attachment downloadall](#x-fjo-repo-release-attachment-downloadall) | 下载指定版本的所有附件资源 |


### x fjo repo release attachment ls

罗列仓库附件资源


- **例子**:

罗列 &lt;owner/repo&gt; 仓库中 ID 为 &lt;releaese_id&gt; 的发行版本中的所有附件资源

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **使用**:

```sh
x fjo repo release attachment|asset ls
```

### x fjo repo release attachment info

获取仓库附件资源详细信息


- **例子**:

查看 &lt;owner/repo&gt; 仓库中 ID 为 &lt;attachment_id&gt; 的附件资源的信息

```sh
x fjo repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **使用**:

```sh
x fjo repo release attachment|asset info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件资源 ID |


### x fjo repo release attachment upload

上传仓库附件资源


- **例子**:

上传 &lt;file_path&gt; 文件作为 &lt;owner/repo&gt; 仓库中 &lt;releaese_id&gt; 发行版本的附件资源

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **使用**:

```sh
x fjo repo release attachment|asset upload <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标上传附件资源文件目录地址, stdin '-' |


### x fjo repo release attachment edit

修改仓库附件资源信息


- **例子**:

修改 &lt;owner/repo&gt; 仓库中附件的名称

```sh
x fjo repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **使用**:

```sh
x fjo repo release attachment|asset edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件资源 ID |


### x fjo repo release attachment rm

删除仓库附件资源


- **例子**:

删除 &lt;owner/repo&gt; 仓库中 ID 为 &lt;attachment_id&gt; 的附件资源

```sh
x fjo repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **使用**:

```sh
x fjo repo release attachment|asset rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件资源 ID |


### x fjo repo release attachment download

下载指定的仓库附件资源


- **例子**:

下载 &lt;owner/repo&gt; 仓库中 ID 为 &lt;attachment_id&gt; 的附件资源

```sh
x fjo repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **使用**:

```sh
x fjo repo release attachment|asset download <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件资源 ID |


### x fjo repo release attachment downloadall

下载指定版本的所有附件资源


- **例子**:

下载 &lt;owner/repo&gt; 仓库中 ID 为 &lt;release_id&gt; 的发布版本的全部附件

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **使用**:

```sh
x fjo repo release attachment|asset downloadall <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发布 ID |
