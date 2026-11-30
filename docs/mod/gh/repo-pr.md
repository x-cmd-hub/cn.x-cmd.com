---
url: /mod/gh/repo-pr.md
---
# x gh repo pr

仓库 pull request 管理

## 例子

罗列出状态为开启的 pull request 列表

```sh
x gh repo pr ls --repo <owner/repo>
```

扁平化合并 &lt;pr_number&gt; pull request 于 &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | 罗列仓库 pull requests |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | 合并 pull request |
| [x gh repo pr create](#x-gh-repo-pr-create) | 创建仓库 pull request |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | 修改仓库 pull request |
| [x gh repo pr info](#x-gh-repo-pr-info) | 输出仓库 pull request 信息 |


### x gh repo pr ls

罗列仓库 pull requests


- **例子**:

罗列出状态为开启的 pull request 列表

```sh
x gh repo pr ls --repo <owner/repo>
```

- **使用**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

合并 pull request


- **例子**:

扁平化合并 &lt;pr_number&gt; pull request 于 &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **使用**:

```sh
x gh repo pr merge <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gh repo pr create

创建仓库 pull request


- **使用**:

```sh
x gh repo pr create
```

### x gh repo pr edit

修改仓库 pull request


- **使用**:

```sh
x gh repo pr edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |


### x gh repo pr info

输出仓库 pull request 信息


- **使用**:

```sh
x gh repo pr info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | PR 序号 |
