---
url: /mod/gh/issue.md
---
# x gh issue

仓库 issue 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh issue ls](#x-gh-issue-ls) | 列出仓库 issue |
| [x gh issue close](#x-gh-issue-close) | 关闭 issue |
| [x gh issue create](#x-gh-issue-create) | 创建 issue |
| [x gh issue edit](#x-gh-issue-edit) | 编辑 issue |
| [x gh issue reopen](#x-gh-issue-reopen) | 重新打开 issue |


### x gh issue ls

列出仓库 issue


- **例子**:

查看 x-cmd/x-cmd 仓库中标签是 bug, 并且已经关闭了的 issue

```sh
x gh issue ls --labels bug --state closed  -r x-cmd/x-cmd
```

- **使用**:

```sh
x gh issue ls
```

### x gh issue close

关闭 issue


- **例子**:

关闭 id 为 20 的 issue

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **使用**:

```sh
x gh issue close <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号 |


### x gh issue create

创建 issue


- **例子**:

在 x-cmd/x-cmd 仓库创建一个标题为 "A new bug" , 内容为 "it is a new bug", 标签为 bug 的 issue

```sh
x gh issue create -r ollama/ollama --title "A new bug" --body "it is a new bug" --labels bug
```

- **使用**:

```sh
x gh issue create
```

### x gh issue edit

编辑 issue


- **使用**:

```sh
x gh issue edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号 |


### x gh issue reopen

重新打开 issue


- **例子**:

重新打开 x-cmd/x-cmd 仓库 id 为 20 的 issue

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **使用**:

```sh
x gh issue reopen <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号 |
