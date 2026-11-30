---
url: /mod/git/part.md
---
# x git part

仓库局部管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x git part cl](#x-git-part-cl) | 稀疏克隆 Git 仓库的最新版本. 只包含顶层目录的所有文件 |
| [x git part ls](#x-git-part-ls) | `git ls-tree` 的简写别名. 罗列树对象的内容 |
| [x git part set](#x-git-part-set) | `x git part checkout set` 的简写别名. 指定设置局部模式 checkout 的文件和目录 |
| [x git part add](#x-git-part-add) | `x git part checkout add` 的简写别名. 添加更新局部模式中 checkout 文件与目录 |
| [x git part checkout](#x-git-part-checkout) | 局部 checkout 模式管理. 'git sparse-checkout' 的封装 |


### x git part cl

稀疏克隆 Git 仓库的最新版本. 只包含顶层目录的所有文件


- **使用**:

```sh
x git part cl|clone <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 远程仓库 url |


### x git part ls

`git ls-tree` 的简写别名. 罗列树对象的内容


- **使用**:

```sh
x git part ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定引用. 默认为 HEAD |


### x git part set

`x git part checkout set` 的简写别名. 指定设置局部模式 checkout 的文件和目录


- **使用**:

```sh
x git part set <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 文件或目录 |


### x git part add

`x git part checkout add` 的简写别名. 添加更新局部模式中 checkout 文件与目录


- **使用**:

```sh
x git part add <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 文件或目录 |


### x git part checkout

局部 checkout 模式管理. 'git sparse-checkout' 的封装


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x git part checkout init](#x-git-part-checkout-init) | 初始化启用局部 checkout 模式 |
| [x git part checkout ls](#x-git-part-checkout-ls) | 罗列当前局部模式 checkout 的文件与目录 |
| [x git part checkout set](#x-git-part-checkout-set) | 设置局部 checkout 模式集合的文件和目录 |
| [x git part checkout add](#x-git-part-checkout-add) | 往局部 checkout 模式集合增加文件与目录 |
| [x git part checkout disable](#x-git-part-checkout-disable) | 禁用局部 checkout 模式. 返回到全仓库模式 |
| [x git part checkout reapply](#x-git-part-checkout-reapply) | 重新应用局部 checkout 模式 |


### x git part checkout init

初始化启用局部 checkout 模式


- **使用**:

```sh
x git part checkout|co init
```

### x git part checkout ls

罗列当前局部模式 checkout 的文件与目录


- **使用**:

```sh
x git part checkout|co ls
```

### x git part checkout set

设置局部 checkout 模式集合的文件和目录


- **使用**:

```sh
x git part checkout|co set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件或目录名. [ 默认全部文件和目录 ] |


### x git part checkout add

往局部 checkout 模式集合增加文件与目录


- **使用**:

```sh
x git part checkout|co add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件或目录 |


### x git part checkout disable

禁用局部 checkout 模式. 返回到全仓库模式


- **使用**:

```sh
x git part checkout|co disable
```

### x git part checkout reapply

重新应用局部 checkout 模式


- **使用**:

```sh
x git part checkout|co reapply
```