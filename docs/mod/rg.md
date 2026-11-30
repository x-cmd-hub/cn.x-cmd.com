---
url: /mod/rg.md
---
# x rg

rg（ripgrep）是类似于 grep 的现代化搜索工具，支持以递归的方式在当前目录中搜索与 regex 模式匹配的行。

`x rg` 是基于 rg 命令、为提升 rg 使用体验而设计的增强模块，具体的增强性改动如下：
1. 简化 rg 命令的安装：在确定当前环境中没有 rg 命令的情况下，`x rg` 会通过 x-cmd pkg 体系以一种不影响用户环境的方式下载安装 rg 。
2. 提供 `--fzfapp` 命令：它借助 fzf 提供了一种以交互模式使用 rg 命令的方法。


::: tip 交互模式下的快捷功能键：
`alt-a`: 选中所有匹配项

`alt-d`: 取消选择所有已选中的项

`ctrl-/`: 隐藏或显示预览窗口

`ctrl-o`: 使用编辑器编辑已选中的项

`ctrl-t`: 切换为 Ripgrep 或 Fzf 搜索模式
:::


## 例子

使用 fzf 为 rg 提供交互式 APP 搜索当前目录

```sh
x rg
```

使用 fzf 为 rg 提供交互式 APP 处理 `x ascii` 命令的结果

```sh
x ascii | x rg
```

使用 fzf 为 rg 提供交互式 APP 搜索指定目录或文件

```sh
x rg --fzfapp ~/.x-cmd.root
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x rg --fzfapp](/mod/rg/--fzfapp.md) | 使用 fzf 为 rg 提供交互式 APP |
| [x rg --cmd](/mod/rg/--cmd.md) | 直接运行 rg 命令 |
