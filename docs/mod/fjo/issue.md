---
url: /mod/fjo/issue.md
---
# x fjo issue

仓库 issue 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x fjo issue ls](#x-fjo-issue-ls) | 列出仓库 issue |
| [x fjo issue create](#x-fjo-issue-create) | 创建 issue |
| [x fjo issue edit](#x-fjo-issue-edit) | 编辑 issue |
| [x fjo issue close](#x-fjo-issue-close) | 关闭 issue |
| [x fjo issue reopen](#x-fjo-issue-reopen) | 重新打开 issue |


### x fjo issue ls

列出仓库 issue


- **例子**:

查看 x-cmd/x-cmd 仓库中标签是 bug, 并且已经关闭了的 issue

```sh
x fjo issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **使用**:

```sh
x fjo issue ls
```

### x fjo issue create

创建 issue


- **例子**:

在 ollama/ollama 仓库创建一个标题为 "A new bug" , 内容为 "it is a new bug" 的 issue

```sh
x fjo issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **使用**:

```sh
x fjo issue create
```

### x fjo issue edit

编辑 issue


- **使用**:

```sh
x fjo issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | issue 状态 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--title` &lt;string&gt; | 标题 |
| `--ref` &lt;base&gt; | 源分支名称或 .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | issue的内容 |
| `--assignees` &lt;Array&gt; | 负责此拉取请求的用户 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--due_date` &lt;timestamp&gt; | 截止日期 |
| `--unset_due_date` | 不设定截止日期 |
| `--json`, `-j` | 以 JSON 格式输出数据 |


### x fjo issue close

关闭 issue


- **例子**:

关闭 id 为 20 的 issue

```sh
x fjo issue close -r x-cmd/x-cmd 20
```

- **使用**:

```sh
x fjo issue close <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号 |


### x fjo issue reopen

重新打开 issue


- **例子**:

重新打开 x-cmd/x-cmd 仓库 id 为 20 的 issue

```sh
x fjo issue reopen -r x-cmd/x-cmd 20
```

- **使用**:

```sh
x fjo issue reopen <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号 |
