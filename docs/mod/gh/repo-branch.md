---
url: /mod/gh/repo-branch.md
---
# x gh repo branch

仓库分支管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo branch ls](#x-gh-repo-branch-ls) | 交互式表格显示仓库分支 |
| [x gh repo branch ll](#x-gh-repo-branch-ll) | 罗列仓库分支列表 |
| [x gh repo branch info](#x-gh-repo-branch-info) | 输出仓库分支详细信息 |
| [x gh repo branch ref](#x-gh-repo-branch-ref) | 输出 Git 数据库的 branch 引用信息 |
| [x gh repo branch create](#x-gh-repo-branch-create) | 创建仓库分支 |
| [x gh repo branch default](#x-gh-repo-branch-default) | 设置仓库默认分支 |
| [x gh repo branch rename](#x-gh-repo-branch-rename) | 仓库分支重命名 |
| [x gh repo branch rm](#x-gh-repo-branch-rm) | 删除仓库分支 |
| [x gh repo branch protection](#x-gh-repo-branch-protection) | 仓库保护分支管理 |


### x gh repo branch ls

交互式表格显示仓库分支


- **例子**:

用交互式 UI, 列出 x-cmd/x-cmd 仓库所有的分支

```sh
x gh repo branch ls -r x-cmd/x-cmd
```

用交互式 UI, 列出 x-cmd/x-cmd 仓库所有受保护的分支

```sh
x gh repo branch ls --protected --repo x-cmd/x-cmd
```

- **使用**:

```sh
x gh repo branch ls
```

### x gh repo branch ll

罗列仓库分支列表


- **例子**:

用终端表格, 列出 x-cmd/x-cmd 仓库所有的分支

```sh
x gh repo branch ll -r x-cmd/x-cmd
```

用终端表格, 列出 x-cmd/x-cmd 仓库所有受保护的分支

```sh
x gh repo branch ll --protected --repo x-cmd/x-cmd
```

- **使用**:

```sh
x gh repo branch ll
```

### x gh repo branch info

输出仓库分支详细信息


- **例子**:

列出 x-cmd/x-cmd 仓库 main 分支的详细信息

```sh
x gh repo branch info --repo x-cmd/x-cmd main
```

- **使用**:

```sh
x gh repo branch info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


### x gh repo branch ref

输出 Git 数据库的 branch 引用信息


- **例子**:

输出 x-cmd/x-cmd 仓库的 main 分支的引用信息

```sh
x gh repo branch ref -r x-cmd/x-cmd main
```

- **使用**:

```sh
x gh repo branch ref <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


### x gh repo branch create

创建仓库分支


- **使用**:

```sh
x gh repo branch create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


### x gh repo branch default

设置仓库默认分支


- **使用**:

```sh
x gh repo branch default <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


### x gh repo branch rename

仓库分支重命名


- **使用**:

```sh
x gh repo branch rename <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支新名称 |


### x gh repo branch rm

删除仓库分支


- **使用**:

```sh
x gh repo branch rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


### x gh repo branch protection

仓库保护分支管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh repo branch protection ls](#x-gh-repo-branch-protection-ls) | 罗列保护分支 |
| [x gh repo branch protection info](#x-gh-repo-branch-protection-info) | 获取保护分支信息 |
| [x gh repo branch protection set](#x-gh-repo-branch-protection-set) | 设置仓库保护分支 |
| [x gh repo branch protection unset](#x-gh-repo-branch-protection-unset) | 移除仓库保护分支策略 |


### x gh repo branch protection ls

罗列保护分支


- **使用**:

```sh
x gh repo branch protection ls
```

### x gh repo branch protection info

获取保护分支信息


- **使用**:

```sh
x gh repo branch protection info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


### x gh repo branch protection set

设置仓库保护分支


- **使用**:

```sh
x gh repo branch protection set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


### x gh repo branch protection unset

移除仓库保护分支策略


- **使用**:

```sh
x gh repo branch protection unset <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名 |
