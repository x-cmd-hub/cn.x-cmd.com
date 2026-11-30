---
url: /mod/gh/pr.md
---
# x gh pr

仓库 pull request 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh pr ls](#x-gh-pr-ls) | 罗列仓库 pull requests |
| [x gh pr merge](#x-gh-pr-merge) | 合并 pull request |
| [x gh pr create](#x-gh-pr-create) | 创建仓库 pull request |
| [x gh pr edit](#x-gh-pr-edit) | 修改仓库 pull request |
| [x gh pr info](#x-gh-pr-info) | 输出仓库 pull request 信息 |


### x gh pr ls

罗列仓库 pull requests


- **例子**:

罗列 ollama/ollama 仓库状态为开启的 pull request 列表

```sh
x gh pr ls --repo ollama/ollama
```

罗列 ollama/ollama 仓库状态为关闭的 pull request 列表

```sh
x gh pr ls --state closed --repo ollama/ollama
```

- **使用**:

```sh
x gh pr ls
```

### x gh pr merge

合并 pull request


- **例子**:

扁平化合并 x-cmd/x-cmd 仓库 PR ID 为 1 的 pull request

```sh
x gh pr merge --repo x-cmd/x-cmd --merge_method squash 1
```

- **使用**:

```sh
x gh pr merge <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gh pr create

创建仓库 pull request


- **例子**:

在 x-cmd-pkg/x-cmd-pkg 仓库新建一个 PR, 标题是 "fix bug", 描述内容是 "fix a bug", 源分支是 my_branch , 目标分支是 main

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" --base main --body "fix a bug"  --head my_branch
```

- **使用**:

```sh
x gh pr create
```

### x gh pr edit

修改仓库 pull request


- **例子**:

把 PR 序号为 1 的 PR 的标题改为 "fix bug"

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" 1
```

- **使用**:

```sh
x gh pr edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gh pr info

输出仓库 pull request 信息


- **例子**:

查看 ollama/ollama 仓库 PR 序号为 1 的 PR

```sh
x gh pr info --repo ollama/ollama 1
```

- **使用**:

```sh
x gh pr info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |
