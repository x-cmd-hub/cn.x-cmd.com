---
url: /mod/advise.md
---
# x advise

通过 advise jso，提供当前命令的建议（completion、help ...）


::: tip
在交互式终端（zsh &gt; 5.0 或 bash）中，可以使用 Tab 获取补全信息
:::

::: tip `___X_CMD_ADVISE_DISABLE` 变量为 1，将关闭 advise 命令补全功能
`___X_CMD_ADVISE_WITHOUT_DESC` 变量为 1 可以控制补全时不显示描述信息

`___X_CMD_LANG` 变量可以控制补全显示的语言（zh 或 en）
:::

::: tip
当 `___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` 变量设置为 1 时，在非 POSIX SHELL 环境（elv、fish、nu、onsh、tcsh）中设置 x-cmd 会触发 advise 的注入。
:::


## 例子

示例: 查看 advise 规范文档（AI 入门必读）

```sh
x advise spec
```

示例: 查看已加载的 advise jso 文件列表

```sh
x advise ls
```

示例: 查看 tldr 的 advise jso 内容

```sh
x advise cat tldr
```

示例: 为命令加载补全配置

```sh
x advise init tldr tldr/advise.jso
```

示例: 更新所有补全资源包

```sh
x advise man update all
```

示例: 使用 Carapace 作为外部补全工具

```sh
x advise addon use carapace
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x advise ls](/mod/advise/ls.md) | 显示所有已加载的 advise jso 文件 |
| [x advise rm](/mod/advise/rm.md) | 删除指定已加载的 advise jso 文件，空默认删除全部 |
| [x advise which](/mod/advise/which.md) | 返回对应已加载的 advise jso 文件路径 |
| [x advise cat](/mod/advise/cat.md) | 显示指定的 advise jso 文件 |
| [x advise init](/mod/advise/init.md) | 使用 advise jso 文件加载命令的补全 |
| [x advise addon](/mod/advise/addon.md) | 选择是否使用外部工具来进行命令补全 |
| [x advise spec](/mod/advise/spec.md) | 展示 advise spec 文档 |
| [x advise man](/mod/advise/man.md) | 管理 x-cmd/advise 和 bash/zsh-completion advise jso 文件 |
| [x advise autoload](/mod/advise/autoload.md) | 管理自动加载 x-cmd 命令补全的模式 |
