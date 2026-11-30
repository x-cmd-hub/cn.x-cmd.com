---
url: /mod/tldr.md
---
# x tldr

内容来源于 [tldr-pages](https://github.com/tldr-pages/tldr) 项目。不同于 help 文档，该模块提供的内容是命令中最常见的几项使用实例（用法）和说明。


::: tip
NO_COLOR、___X_CMD_TLDR_NO_BACKGROUND、___X_CMD_TLDR_ENABLE_COLOR 变量会影响 tldr 文档的显示
:::

::: tip fzf app 支持以下功能快捷键:
`ctrl-w`: 切换预览窗口的内容换行模式

`ctrl-r`: 更改预览窗口的布局
:::


## 例子

示例: 查看 git 命令的常用用法

```sh
x tldr git
```

示例: 查看 git checkout 子命令的用法

```sh
x tldr git checkout
```

示例: 使用 fzf 交互式浏览所有 TLDR 文档

```sh
x tldr --fz
```

示例: 使用 tlfz 快捷命令启动 fzf 浏览

```sh
x tlfz
```

示例: 设置 tldr 的首选语言为简体中文，之后 'x tldr git' 即以中文显示

```sh
x tldr --lang zh
```

示例: 直接显示 python 的 TLDR 文档内容

```sh
x tldr --cat python
```

示例: 查看 tar 命令文档的文件路径

```sh
x tldr --which tar
```

示例: 更新 TLDR 文档资源包

```sh
x tldr --update
```

## 使用

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 命令名称 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--help`, `-h` | 展示 help 文档 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tldr --version](/mod/tldr/--version.md) | 显示 tldr 当前的版本 |
| [x tldr --update](/mod/tldr/--update.md) | 更新 tldr 资源文件 |
| [x tldr --ls](/mod/tldr/--ls.md) | 列出所有可能的命令和代码示例 |
| [x tldr --lang](/mod/tldr/--lang.md) | 设置首选语言或显示候选语言（默认为英语） |
| [x tldr --which](/mod/tldr/--which.md) | 查看命令对应的 tldr 文档路径 |
| [x tldr --cat](/mod/tldr/--cat.md) | 显示命令的 tldr 文档或编程语言的代码示例 |
| [x tldr --app](/mod/tldr/--app.md) | 使用 app 显示命令的 tldr 文档 |
| [x tldr --fz](/mod/tldr/--fz.md) | 采用 fzf 搜索和显示 TLDR |
