---
url: /mod/gt/issue.md
---
# x gt issue

Issue 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt issue ls](#x-gt-issue-ls) | 罗列 issue |
| [x gt issue info](#x-gt-issue-info) | 获取 issue 详细信息 |
| [x gt issue create](#x-gt-issue-create) | 创建 issue |
| [x gt issue edit](#x-gt-issue-edit) | 编辑 issue |


### x gt issue ls

罗列 用户&#124;仓库&#124;企业 issue



`x gt issue ls` 是一个多命令复合命令, 旨在方便快速使用
* `x gt user issue`
* `x gt repo issue ls`
* `x gt enterprise issue ls`

如果你需要更多控制指令或者编写脚本, 请使用他们


- **例子**:

罗列当前用户的 issues

```sh
x gt issue ls
```

罗列 &lt;owner/repo&gt; 仓库 issues

```sh
x gt issue ls <owner/repo>
```

罗列 &lt;enterprise_address&gt; 企业 issues

```sh
x gt issue ls <enterprise_address>
```

- **使用**:

```sh
x gt issue ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 所属空间地址(企业&#124;仓库 owner/repo)[可选: 使用当前用户] |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--direction` &lt;asc,desc&gt; | 排序方向 |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue 状态 |
| `--labels` &lt;label(separator ,)&gt; | 标签过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt issue info

获取 issue 详细信息



`x gt issue info` 是一个多命令复合命令, 旨在方便快速使用
* `x gt repo issue info`
* `x gt enterprise issue info`

如果你需要更多控制指令或者编写脚本, 请使用他们


- **例子**:

获取输出 &lt;owner&gt;/&lt;repo&gt; 仓库的 &lt;issue_number&gt; issue 信息

```sh
x gt issue info --owner <owner>/<repo> <issue_number>
```

获取输出 &lt;owner&gt;/&lt;repo&gt; 仓库的 &lt;issue_number&gt; issue 信息

```sh
x gt issue info <owner>/<repo>/<issue_number>
```

获取输出 &lt;enterprise_address&gt; 企业的 &lt;issue_number&gt; issue 信息

```sh
x gt issue info --owner <enterprise_address> <issue_number>
```

获取输出 &lt;enterprise_address&gt; 企业的 &lt;issue_number&gt; issue 信息

```sh
x gt issue info <enterprise_address>/<issue_number>
```

- **使用**:

```sh
x gt issue info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号(区分大小写，无需添加 # 号) |


### x gt issue create

创建 issue


- **使用**:

```sh
x gt issue create [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--owner` &lt;path&gt; | 所属空间地址 (企业名ownerPath/RepoPath) |
| `--title` &lt;title&gt; | issue 标题 |
| `--body` &lt;str&gt; | issue 内容 (支持 markdown) |
| `--type` &lt;issue_type&gt; | 自定义 issue 类型(非企业默认 issue 类型为“任务”) |
| `--assignee` &lt;user_login&gt; | issue 负责人 |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue 协助者 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--labels` &lt;label(separator ,)&gt; | 标签名 |
| `--program` &lt;id&gt; | 项目 ID |
| `--security` | 标记为私有 issue |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt issue edit

编辑 issue


- **例子**:

变更 &lt;enterprise_address&gt; 企业的 &lt;issue_number&gt; issue 状态为进行中

```sh
x gt issue edit --owner <enterprise_address> --state progressing <issue_number>
```

- **使用**:

```sh
x gt issue edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号(区分大小写，无需添加 # 号) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--owner` &lt;path&gt; | 所属空间地址 (企业名ownerPath/RepoPath) |
| `--state` &lt;open,progressing,closed&gt; | issue 状态 |
| `--title` &lt;title&gt; | issue 标题 |
| `--body` &lt;str&gt; | issue 内容 (支持 markdown) |
| `--type` &lt;issue_type&gt; | 自定义 issue 类型(非企业默认 issue 类型为“任务”) |
| `--assignee` &lt;user_login&gt; | issue 负责人 |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue 协助者 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--labels` &lt;label(separator ,)&gt; | 标签名 |
| `--program` &lt;id&gt; | 项目 ID |
| `--security` | 标记为私有 issue |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
