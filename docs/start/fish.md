---
url: /start/fish.md
---

<h1 class="visually-hidden">fish</h1>

## 概述

fish（Friendly Interactive Shell）是一个友好易用的智能命令行 shell。x-cmd 工具集已融入 fish，为你的命令行之旅增添更多乐趣和效率。

## 安装 x-cmd

::::ol
:::li 一键安装
通过 curl 或 wget 安装：

```bash
curl https://get.x-cmd.com | sh
```

或

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li 启动时自动加载
设置 fish 配置文件，启动时自动加载 x-cmd：

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

如果当前 shell 已安装 x 命令（如 bash），可直接使用：

```bash
x fish --setup
```
:::
::::

:::info 小贴士
- 没有安装 fish？`x fish` 会帮你下载并启动最新稳定版
- `x fish` 优先使用系统已安装的 fish，没有则自动下载
:::

## 主题定制

虽然 x-cmd [theme 模块](/mod/theme.md) 只支持 POSIX shell，但可以通过 x-cmd 使用 ohmyposh 和 starship 主题：

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd 分别开发了 [starship 模块](/mod/starship.md) 和 [ohmyposh 模块](/mod/ohmyposh.md)，提供自动安装配置、主题预览等功能。

:::info 重要提示
- 设置主题后，fish 启动加载 x-cmd 时会自动加载主题，无需手动修改配置文件
- ohmyposh 对 fish 3.3 以下版本支持较差，建议升级到 3.3 或更高版本，或选择 starship
:::

## 智能补全

启动 x-cmd 后，fish 的命令补全功能将自动激活。

## `x fish --setup` 原理

fish 默认加载 `$HOME/.config/fish/config.fish` 文件。`x fish --setup` 在该文件开头添加：

```fish
test ! -e "$HOME/.x-cmd.root/local/data/fish/rc.fish" || source "$HOME/.x-cmd.root/local/data/fish/rc.fish"  # boot up x-cmd.
```

同时初始化 `$HOME/.x-cmd.root/local/data/fish/rc.fish` 文件，源码可在 [x-cmd 仓库](https://github.com/x-cmd/x-cmd/blob/main/mod/fish/lib/rc/rc.fish) 查看。

## `x fish`：运行 fish 脚本

即使没有预装 fish，也可使用 `x fish` 下载并运行 fish 脚本：

```bash
x fish                  # 交互式 fish shell

x hi.fish               # 运行当前目录下的 hi.fish 脚本
x fish hi.fish          # 等价命令

x ljh:hi.fish           # 运行 x-cmd hub 上 ljh 作者共享的脚本
x fish ljh:hi.fish      # 等价命令
```

更多关于 [x-cmd hub 服务](https://hub.x-cmd.com) 的信息，请参考 [hub 模块文档](/mod/hub.md)。

## 在 fish 脚本中使用 x-cmd

### x-cmd 已安装

如果环境已安装 x-cmd，直接使用 `x fish` 运行脚本：

```fish
# v0.5.10 及以上版本支持
source $HOME/.x-cmd.root/boot/rc.fish

# 现在可以在脚本中使用 x 命令
```

**注意：**
- 与其他 shell 不同，fish 在执行脚本（非交互模式）时默认会加载 `config.fish`
- 可使用 `--no-config` 或 `-N` 参数禁止加载

### 按需安装 x-cmd

在 fish 脚本中按需安装 x-cmd（确保环境已安装 curl 或 wget）：

```fish
test -f "$HOME/.x-cmd.root/X" || ! command -v curl || curl https://get.x-cmd.com | sh
test -f "$HOME/.x-cmd.root/X" || ! command -v wget || wget -O- https://get.x-cmd.com | sh

# v0.5.10 及以上版本支持
source $HOME/.x-cmd.root/boot/rc.fish
# 现在可以在脚本中使用 x 命令
```

如有问题，欢迎到 [x-cmd 源码仓库](https://github.com/x-cmd/x-cmd) [反馈](/start/community.md)。
