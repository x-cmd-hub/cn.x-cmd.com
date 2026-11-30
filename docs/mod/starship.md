---
url: /mod/starship.md
---
# x starship

starship 是一个适用于多种 Shell 的极简、超快且无限可定制的命令行提示！

有关入门指南的详细说明，请查看 https://starship.rs 上的文档。



starship 模块是为 starship 设计的增强型模块，用户可以一键轻松切换主题。

该模块还包括一个主题预览功能，允许用户直接在命令行中预览不同的主题，简化了选择和更改主题的过程。


::: tip
当前模块 try/untry 功能仅适用于 bash 和 zsh 环境
:::

::: tip
使用 starship 模块的主题将覆盖当前环境的 STARSHIP_CONFIG 变量
:::


## 例子

调用 `x starship fz` 命令，交互式预览 starship 主题

```sh
x starship
```

全局使用 'gruvbox-rainbow' 主题

```sh
x starship use gruvbox-rainbow
```

全局使用自定义配置主题

```sh
x starship use path/to/custom.toml
```

取消全局使用的主题

```sh
x starship unuse
```

在当前会话尝试使用 'pastel-powerline' 主题

```sh
x starship try pastel-powerline
```

查看当前使用的主题配置

```sh
x starship current
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x starship ls](/mod/starship/ls.md) | 罗列所有主题 |
| [x starship fz](/mod/starship/fz.md) | 交互式罗列所有主题的预览效果 |
| [x starship which](/mod/starship/which.md) | 获取指定主题的配置文件路径 |
| [x starship update](/mod/starship/update.md) | 更新所有主题配置和预览文件 |
| [x starship use](/mod/starship/use.md) | 全局使用指定的主题 |
| [x starship unuse](/mod/starship/unuse.md) | 取消全局使用的主题 |
| [x starship try](/mod/starship/try.md) | 在当前会话尝试使用指定主题 |
| [x starship untry](/mod/starship/untry.md) | 取消当前会话尝试使用的主题 |
| [x starship current](/mod/starship/current.md) | 显示当前使用的提示主题 |
| [x starship feature](/mod/starship/feature.md) | 管理当前主题的 feature 功能 |
| [x starship --](/mod/starship/--.md) | 使用 starship 原生命令 |
