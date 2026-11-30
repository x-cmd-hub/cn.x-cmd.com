---
url: /mod/cosmo.md
---
# x cosmo

cosmo 系列的应用程序是指用 Cosmopolitan C Library 编译的软件工具。Cosmopolitan 是由 Justine Tunney 开发的开源项目，它旨在将 C/C++ 程序编译成能在 Windows、Linux、macOS 等多个操作系统上运行的通用二进制文件（无需虚拟机或解释器）。

关于 Cosmopolitan 项目的更多介绍，请访问 https://justine.lol/cosmopolitan/


::: tip
`x cosmo <bin>` 默认使用 APE 加载程序（首次使用时自动下载）来执行 bin，相当于 `x cosmo --ape run <bin>`
:::


## 例子

交互式选择要使用的程序

```sh
x cosmo
```

使用 cosmo 的 lua 二进制

```sh
x cosmo lua
```

将 lua 安装到指定目录

```sh
x cosmo -i lua <target directory>
```

以 TUI 方式在当前的 PATH 变量的目录列表中选择一个目录，并将 `make` 安装到该目录下

```sh
x cosmo -i make
```
## 介绍



cosmo 模块皆在于帮助用户快速安装并使用 [Cosmopolitan Libc](https://github.com/jart/cosmopolitan) 系列的二进制文件。



:::info

Cosmopolitan Libc 使 C 语言成为一种编译一次，到处运行的语言，就像 Java 一样，但它不需要解释器或虚拟机。

相反，它重新配置了标准的 GCC 和 Clang，以输出一个 POSIX 标准的多语言格式，可以在 Linux + Mac + Windows + FreeBSD + OpenBSD + NetBSD + BIOS 上以最佳性能和最占用空间运行。

它是由传奇程序员 [Justin Tunney](https://justine.lol/) 创建的。看她的作品，汝等大牛，亦将折服 !

:::



该模块默认使用 cosmo APE 加载程序来运行二进制文件:


- 避免了在 WINE 和 WSL 等环境中直接运行 cosmo 二进制所遇到的启动问题
- 该方式的启动所需时间更短



另外，模块还提供了:


- 交互式 UI: 输入 `x cosmo`， 使用交互列表列出 cosmo 所有的二进制文件，以帮助用户更便捷地进行搜索，减少输入错误。
- 全局安装：用户可以使用 `x cosmo -i` 命令将二进制安装到 `/usr/bin` 目录，无需指定加载程序来执行。
- 模块集成: x-cmd 部分模块已经集成了 cosmo 的二进制，例如 make 和 qjs, 用户可直接 `x make` 和 `x qjs` 调用。

## 使用

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 应用程序名 |
| `#2` | 程序的参数 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cosmo use](/mod/cosmo/use.md) | 将工具安装到当前用户的全局环境中 |
| [x cosmo unuse](/mod/cosmo/unuse.md) | 取消在全局环境中使用指定程序 |
| [x cosmo --install](/mod/cosmo/--install.md) | 将应用程序安装到指定目录 |
| [x cosmo --ape](/mod/cosmo/--ape.md) | 使用和注册 APE 加载程序 |
| [x cosmo --run](/mod/cosmo/--run.md) | 运行 cosmo 系列的指定应用程序 |
| [x cosmo --add](/mod/cosmo/--add.md) | 安装部署指定应用程序 |
| [x cosmo --ll](/mod/cosmo/--ll.md) | 列出所有可用的应用程序 |
| [x cosmo --ls](/mod/cosmo/--ls.md) | 以交互方式查看应用程序 |
| [x cosmo --which](/mod/cosmo/--which.md) | 获取指定应用程序的安装路径 |
| [x cosmo --author](/mod/cosmo/--author.md) | 查看有关 Cosmopolitan 作者的更多信息 |
