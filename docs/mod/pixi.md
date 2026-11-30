---
url: /mod/pixi.md
---
# x pixi

Pixi 是一款基于 conda 生态系统的跨平台、多语言包管理器和工作流工具 (官网: https://prefix.dev/)。

本模块优先执行当前环境可用的 pixi, 如果没有, 则会自动调用 `x pixi --install` 进行安装激活.

本模块旨在提升 Pixi 的用户体验，例如通过使用 Codeberg 的 Pixi 镜像加速中国地区用户的下载速度。

此外，还提供 `la` 命令用于交互式搜索和预览可安装的 Pixi 包，以及 `use`/`unuse` 等 x-cmd 风格命令来管理当前用户环境下的全局软件包。

## 例子

在用户环境中安装 fish 和 jq，等同于 `pixi global install fish jq`

```sh
x pixi use fish jq
```

查看在用户环境中安装的软件包及其依赖

```sh
x pixi use ls
```

使用交互式 APP 搜索所有可用的软件包

```sh
x pixi
```

使用 pixi 在全局安装 yq 命令

```sh
x pixi g install yq
```

在当前用户环境中激活 pixi; 新启动的 shell 会自动加载 pixi 的环境变量,

```sh
x pixi --activate
```

在当前用户环境中取消激活 pixi; 新启动的 shell 将不会自动加载 pixi 的环境变量

```sh
x pixi --deactivate
```

显式安装 pixi（默认安装 latest 版本）

```sh
x pixi --upgrade
```

下载 pixi（默认安装 latest 版本）, 并在当前用户环境中激活. 注意, 一般用户不需要显式调用这个函数, `x pixi` 使用时会按需调用这个函数.

```sh
x pixi --install
```
## 介绍



`x pixi` 模块是由 x-cmd 团队使用 posix shell 实现的 pixi 命令增强工具。它能优化 pixi 命令的安装和使用体验，具体如下：
1. 提供带有 advise 的自动补全功能。对于中国区用户，我们还提供了汉化版的 advise。
2. 对于中国区用户，考虑到访问 Github 的网络问题，我们借助 Codeberg 上的镜像来帮助用户快速下载安装 pixi。
3. 提供文档搜索功能。支持从命令行上搜索 pixi.sh 网站的文档内容，以便用户能快速获取所需的 pixi 命令文档。
4. 提供 `la` 命令。在交互环境中，它用 `fzf` 作为交互框架，能帮用户快速查找所需的软件和查看软件的信息。



## prefix-dev/pixi



[`pixi`](https://github.com/prefix-dev/pixi) 是 [prefix-dev 团队](https://github.com/prefix-dev) 用 Rust 开发的软件包和工作流管理工具。它能下载安装各种软件工具（如 python, git, vim ,jq 等），能管理项目的环境、依赖项、任务等。



它建立在 conda 生态系统基础之上，兼容 conda 和 PyPI 生态。相比于 conda，pixi 整体编译为单个可执行文件，依赖解析和软件包安装速度更快，内存占用更低，项目管理功能更加全面，非常适合追求轻量、高效的 Conda 用户。

## 使用

```sh
x pixi [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `pixi` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pixi unuse](/mod/pixi/unuse.md) | 在用户环境卸载软件包，等同于 `x pixi use rm`, 或者 `pixi global unstall` |
| [x pixi use](/mod/pixi/use.md) | 管理用户环境中的软件包. 默认等同于 `x pixi use add <pkg> [pkg...]` `pixi global install <pkg> [pkg...]` |
| [x pixi --install](/mod/pixi/--install.md) | 安装指定版本的 pixi |
| [x pixi --uninstall](/mod/pixi/--uninstall.md) | 卸载 pixi 并清除相关数据（HOME 目录下的 .pixi 目录） |
| [x pixi --activate](/mod/pixi/--activate.md) | 激活 pixi, 使全局安装的软件可以直接运行 |
| [x pixi --deactivate](/mod/pixi/--deactivate.md) | 取消激活 pixi, 新启动的 shell 将不会自动加载 pixi 的环境变量(例如 PATH); 因此 pixi 全局安装的软件将不能直接运行 |
| [x pixi --upgrade](/mod/pixi/--upgrade.md) | 更新 pixi 到最新版本 |
| [x pixi la](/mod/pixi/la.md) | 列出 pixi 支持的包 |
| [x pixi ddgo](/mod/pixi/ddgo.md) | 在 pixi.sh 网站中搜索指定内容 |
| [x pixi --](/mod/pixi/--.md) | 直接运行 pixi 命令 |
