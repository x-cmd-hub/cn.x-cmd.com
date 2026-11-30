---
url: /mod/advise/autoload.md
---
# x advise autoload

管理自动加载 x-cmd 命令补全的模式


::: tip auto: 自动加载（默认）。在加载 'x-cmd/advise' 和 'bash/zsh-completion' 之前，会检测当前环境是否已加载 'bash/zsh-completion' 和 'carapace'，避免被 'x-cmd' 补全功能覆盖；
all: 全部加载，加载 'x-cmd' 相关的命令补全，以及 'x-cmd/advise' 和 'bash/zsh-completion' 的命令补全；

x: 仅加载 'x-cmd' 相关命令的补全，不加载 'x-cmd/advise' 和 'bash/zsh-completion' 的命令补全；

never: 禁用所有 'x-cmd' 的命令补全功能。
:::


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | 获取当前命令补全自动加载的模式, (默认为 auto) |
| [x advise autoload set](#x-advise-autoload-set) | 设置当前命令补全自动加载的模式 |


### x advise autoload get

获取当前命令补全自动加载的模式, (默认为 auto)


- **使用**:

```sh
x advise autoload get
```

### x advise autoload set

设置当前命令补全自动加载的模式


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | 自动加载（默认）。在加载 'x-cmd/advise' 和 'bash/zsh-completion' 之前，会检测当前环境是否已加载 'bash/zsh-completion' 和 'carapace'，避免被 'x-cmd' 补全功能覆盖 |
| [x advise autoload set all](#x-advise-autoload-set-all) | 全部加载，加载 'x-cmd' 相关的命令补全，以及 'x-cmd/advise' 和 'bash/zsh-completion' 的命令补全 |
| [x advise autoload set x](#x-advise-autoload-set-x) | 仅加载 'x-cmd' 相关命令的补全，不加载 'x-cmd/advise' 和 'bash/zsh-completion' 的命令补全 |
| [x advise autoload set never](#x-advise-autoload-set-never) | 禁用所有 'x-cmd' 的命令补全功能 |


### x advise autoload set auto

自动加载（默认）。在加载 'x-cmd/advise' 和 'bash/zsh-completion' 之前，会检测当前环境是否已加载 'bash/zsh-completion' 和 'carapace'，避免被 'x-cmd' 补全功能覆盖


- **使用**:

```sh
x advise autoload set auto
```

### x advise autoload set all

全部加载，加载 'x-cmd' 相关的命令补全，以及 'x-cmd/advise' 和 'bash/zsh-completion' 的命令补全


- **使用**:

```sh
x advise autoload set all
```

### x advise autoload set x

仅加载 'x-cmd' 相关命令的补全，不加载 'x-cmd/advise' 和 'bash/zsh-completion' 的命令补全


- **使用**:

```sh
x advise autoload set x
```

### x advise autoload set never

禁用所有 'x-cmd' 的命令补全功能


- **使用**:

```sh
x advise autoload set never
```