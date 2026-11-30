---
url: /mod/ohmyposh.md
---
# x ohmyposh

oh-my-posh 是一个跨平台工具，用于渲染你的提示符。

它可以在任何地方使用相同的配置，提供一致的体验，无论你在哪里。

有关入门指南的详细说明，请查看 https://ohmyposh.dev 上的文档。



ohmyposh 模块是一个为 oh-my-posh 设计的增强模块，帮助用户下载主题资源包，使主题更改变得更加容易。

该模块还包括一个主题预览功能，允许用户在命令行中直接预览不同主题，简化了主题选择和更换的过程。


::: tip
当前模块 try/untry 功能仅适用于 bash 和 zsh 环境
:::

::: tip
使用 ohmyposh 模块的主题将覆盖当前环境的 POSH_THEME 变量
:::

::: tip
1_shell 主题不兼容 xonsh，详情请查看 github.com/JanDeDobbeleer/oh-my-posh/issues/6282
:::


## 例子

调用 `x ohmyposh fz` 命令，交互式预览 oh-my-posh 主题

```sh
x ohmyposh
```

全局使用 montys 主题

```sh
x ohmyposh use montys
```

全局使用自定义配置主题

```sh
x ohmyposh use <custom file path>
```

取消全局使用的主题

```sh
x ohmyposh unuse
```

在当前会话尝试使用 agnoster 主题

```sh
x ohmyposh try agnoster
```

查看当前使用的主题配置

```sh
x ohmyposh current
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ohmyposh ls](/mod/ohmyposh/ls.md) | 罗列所有主题 |
| [x ohmyposh fz](/mod/ohmyposh/fz.md) | 交互式罗列所有主题的预览效果 |
| [x ohmyposh which](/mod/ohmyposh/which.md) | 获取指定主题的配置文件路径 |
| [x ohmyposh update](/mod/ohmyposh/update.md) | 更新所有主题配置和预览文件 |
| [x ohmyposh use](/mod/ohmyposh/use.md) | 全局使用指定的主题 |
| [x ohmyposh unuse](/mod/ohmyposh/unuse.md) | 取消全局使用的主题 |
| [x ohmyposh try](/mod/ohmyposh/try.md) | 在当前会话尝试使用指定主题 |
| [x ohmyposh untry](/mod/ohmyposh/untry.md) | 取消当前会话尝试使用的主题 |
| [x ohmyposh current](/mod/ohmyposh/current.md) | 显示当前使用的提示主题 |
| [x ohmyposh feature](/mod/ohmyposh/feature.md) | 管理当前主题的 feature 功能 |
| [x ohmyposh --](/mod/ohmyposh/--.md) | 使用 oh-my-posh 原生命令 |
