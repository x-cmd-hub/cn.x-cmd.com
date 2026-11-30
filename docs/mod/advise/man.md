---
url: /mod/advise/man.md
---
# x advise man

管理 x-cmd/advise 和 bash/zsh-completion advise jso 文件

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | 展示当前 x-cmd/advise 和 completion 所支持的补全命令列表 |
| [x advise man update](#x-advise-man-update) | 检查更新 x-cmd/advise 和 completion 下载包 |
| [x advise man rm](#x-advise-man-rm) | 删除 x-cmd/advise 或 bash/zsh-completion 中指定的补全文件 |
| [x advise man which](#x-advise-man-which) | 返回 x-cmd/advise 或 bash/zsh-completion 中指定的补全文件路径 |
| [x advise man load](#x-advise-man-load) | 加载使用 x-cmd/advise 或 bash/zsh-completion 的命令补全 |


### x advise man ls

展示当前 x-cmd/advise 和 completion 所支持的补全命令列表



::: warning
如果 BASH_VERSION 小于 4.2, 则不能使用 bash-completion
:::


- **使用**:

```sh
x advise man ls
```

### x advise man update

检查更新 x-cmd/advise 和 completion 下载包


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | 强制更新下载 x-cmd/advise 包 |
| [x advise man update completion](#x-advise-man-update-completion) | 强制更新下载 bash/zsh-completion 包 |
| [x advise man update all](#x-advise-man-update-all) | 强制更新下载 x-cmd/advise 和 bash/zsh-completion 包 |


### x advise man update x-cmd

强制更新下载 x-cmd/advise 包


- **使用**:

```sh
x advise man update x-cmd
```

### x advise man update completion

强制更新下载 bash/zsh-completion 包


- **使用**:

```sh
x advise man update completion
```

### x advise man update all

强制更新下载 x-cmd/advise 和 bash/zsh-completion 包


- **使用**:

```sh
x advise man update all
```

### x advise man rm

删除 x-cmd/advise 或 bash/zsh-completion 中指定的补全文件


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | 删除 x-cmd/advise 中指定的补全文件 |
| [x advise man rm completion](#x-advise-man-rm-completion) | 删除 bash/zsh-completion 中指定的补全文件 |


### x advise man rm x-cmd

删除 x-cmd/advise 中指定的补全文件


- **使用**:

```sh
x advise man rm x-cmd <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | x-cmd/advise 补全文件 |


### x advise man rm completion

删除 bash/zsh-completion 中指定的补全文件


- **使用**:

```sh
x advise man rm completion <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | bash/zsh-completion 补全文件 |


### x advise man which

返回 x-cmd/advise 或 bash/zsh-completion 中指定的补全文件路径



::: warning
如果 BASH_VERSION 小于 4.2, 则不能使用 bash-completion
:::


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | 返回 x-cmd/advise 中指定的补全文件路径 |
| [x advise man which completion](#x-advise-man-which-completion) | 返回 bash/zsh-completion 中指定的补全文件路径 |


### x advise man which x-cmd

返回 x-cmd/advise 中指定的补全文件路径



::: tip
使用 `x advise man ls x-cmd` 可以查看有哪些 x-cmd/advise 命令补全
:::


- **使用**:

```sh
x advise man which x-cmd <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | x-cmd/advise 补全文件 |


### x advise man which completion

返回 bash/zsh-completion 中指定的补全文件路径



::: tip
使用 `x advise man ls completion` 可以查看有哪些 bash/zsh-completion 命令补全
:::


- **使用**:

```sh
x advise man which completion <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | bash/zsh-completion 补全文件 |


### x advise man load

加载使用 x-cmd/advise 或 bash/zsh-completion 的命令补全



::: warning
如果 BASH_VERSION 小于 4.2, 则不能使用 bash-completion
:::


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | 加载使用 x-cmd/advise 的命令补全 |
| [x advise man load completion](#x-advise-man-load-completion) | 加载使用 bash/zsh-completion 的命令补全 |
| [x advise man load all](#x-advise-man-load-all) | 加载使用 x-cmd/advise 和 bash/zsh-completion 的命令补全 |


### x advise man load x-cmd

加载使用 x-cmd/advise 的命令补全


- **使用**:

```sh
x advise man load x-cmd <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | x-cmd/advise 补全文件 |


### x advise man load completion

加载使用 bash/zsh-completion 的命令补全


- **使用**:

```sh
x advise man load completion
```

### x advise man load all

加载使用 x-cmd/advise 和 bash/zsh-completion 的命令补全


- **使用**:

```sh
x advise man load all
```