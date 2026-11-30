---
url: /mod/theme.md
---
# x theme

更改命令行主题，全局管理所有与 x 相关的交互部件的显示风格。

如果想在线查看介绍以及主题，可访问 https://x-cmd.com/theme/


::: tip
变量 `___X_CMD_THEME_RELOAD_DISABLE` 控制是否加载主题
:::


## 例子

开启主题预览客户端选择主题

```sh
x theme
```

查看当前使用的主题配置

```sh
x theme current
```

使用并设置 'robby' 作为命令行主题

```sh
x theme use robby
```

尝试在当前命令行主题中使用 festival emoji

```sh
x theme feature try emoji -t festival
```

设置全局的主题 feature 默认启用 transient 功能

```sh
x theme feature use transient_enable always
```

设置全局的主题 feature 默认关闭 transient 功能

```sh
x theme feature use transient_enable never
```
## 介绍



`theme` 模块用来全局管理所有与 `x` 相关的交互部件的显示风格。如同 x-cmd 的兼容性一样，`theme` 可用于 ash, dash, bash, zsh。

`theme` 中所设立的主题，除了影响命令行提示符的显示，还会影响 x-cmd 所提供的交互部件的配色，例如 x-cmd 常用的表格部件的配色，就会随着 `theme` 主题颜色变化而调整。



而在命令行显示增强，已经存在很多很好的方案: oh-my-zsh, oh-my-bash, zinit。

关于为什么要做这个模块，请看[为何再造轮子](/theme/why.md)。



设计上，相比在功能上追赶上述前辈方案，我更关注的是 `theme` 模块如何感知环境从而实现调整，以给用户最佳体验。

性能上，我们已经发现在 windows/**MSYS**（例如 git-for-windows）的效率问题，作了一些调整和优化，以保证用户体验。



## 在环境感知自适应所作的尝试


1. 当你进入到一个路径很长的目录时，prompt 就会变得一塌糊涂，theme 提供的解决方案有如下两个，各个 theme 根据自身定位 以及 环境感知选择相应的方式:
   1. 长路径自动换行 -- 对于所要显示的当前路径很长时，theme会把路径信息独立成一行，其它信息则在另一行，来保证输入命令的可视性和舒适性
   2. 路径只保留最后一级，或者最后两级，或者根据长度选择最后两级还是最后三级
2. 感知是 vscode，还是 gnome （Ubuntu 那个默认深红色背景的系统终端），还是 apple terminal，根据不同的终端软件更改主题的行为
3. 通过 htag（host tag，用于标注本地服务器是生产环境还是开发环境，详情请见 htag `x htag --help`, 对重要的产品环境进行提醒
4. 感知终端是8色，256色，还是真彩色，自动进行颜色调整
5. 根据项目文件夹的类型 （git? node? python?），进行信息的显隐



## 主题和 `l`



上述的环境感知介绍是设计原则，当前并不是所有 主题方案 都能按照该理念进行实现，当前做得最完善的默认主题方案 `l`。



关于官方 `l` 系列主题的设计，设计的优先级是：


1. 命令交互体验（协助快速输入正确的命令，清楚获得命令结果及结束状态）
2. 在多种不同默认终端的幸存能力（例如以系统8色进行设计，简化效果以减少对系统性能的影响）
3. 长时使用的舒适度 优先于 视觉效果



## 自定义主题



在可配置性上，theme 是作了考虑的，但由于当前还在观察和调整当中，我们建议用户先使用提供的主题。



我们向自定义主题的用户提供三种技术方案:


1. 基于一款主题，通过环境变量改配色。
2. 基于一款主题，通过重新实现某些函数，除了更改配色之外，还能实现部件行为的改变。
3. 重定义主题函数，新写一个主题，但可以复用官方提供主题部件函数。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x theme ls](/mod/theme/ls.md) | 罗列所有主题 |
| [x theme use](/mod/theme/use.md) | 全局使用命令行提示主题 |
| [x theme unuse](/mod/theme/unuse.md) | 取消设置主题 |
| [x theme try](/mod/theme/try.md) | 仅在当前会话尝试指定主题 |
| [x theme untry](/mod/theme/untry.md) | 取消 'try' 命令设置的主题 |
| [x theme update](/mod/theme/update.md) | 更新 theme 资源包 |
| [x theme font](/mod/theme/font.md) | 使用 font 模块安装字体 |
| [x theme current](/mod/theme/current.md) | 显示当前使用的提示主题 |
| [x theme feature](/mod/theme/feature.md) | 管理当前主题的 feature 功能 |
| [x theme statusline](/mod/theme/statusline.md) | 管理 Claude Code 的状态栏组件 |
