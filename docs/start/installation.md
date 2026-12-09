---
url: /start/installation.md
---

# 安装指南

本指南概述如何在各种 Shell 环境和操作系统中安装、更新和卸载 x-cmd。

x-cmd 是一个采用 Posix Shell 兼容语法开发的命令行库/工具箱, 以灵活轻便为首要设计目标。为最大限度地减少对系统的影响，x-cmd 核心运行仅依赖系统预装命令，并仅在用户目录下活动，因此安装和绝大部分使用场景并不需要 root 权限.

不同系统和 Shell 之间存在差异。感谢用户的反馈与支持, x-cmd 已针对这些差异提供相应的解决方案。

安装成功后，欢迎阅读 [入门指南](/start/get-started.md) ~ 该指南将引导您快速掌握 x-cmd 的核心功能，包括自动补全、主题定制、模块管理和包管理。

## 使用 Posix Shell 安装脚本

最便捷的安装方式是使用 x-cmd 官方提供的安装脚本，托管在 [get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html)。

该脚本采用 Posix Shell 兼容语法编写, 用户可以采用 `curl` 或 `wget` 下载, 并直接在 **bash、zsh、dash、ash** 下运行。

::::ul
:::li 使用 `curl` 命令安装
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li 使用 `wget` 命令安装
```sh
eval "$(wget -O- https://get.x-cmd.com)"
```
:::
::::

<Terminal
   demo="/start/install-cmd-curl.cn.json,/start/install-cmd-wget.cn.json"
   btn="curl,wget"
   name="curl,wget"
   desc="curl 命令安装,wget 命令安装"
   size="large"
/>

## 在 Fish, Elvish, Nushell, xonsh, tcsh 下安装

由于安装脚本使用 POSIX shell 语法编写，在非 POSIX shell 环境无法直接运行，请使用以下命令：

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

安装后, 为了能在 Shell 启动时自动加载 x-cmd, 使用 `x <shell-name> --setup` 命令配置：

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

专题文档：
- [fish](/start/fish.md)
- [elvish](/start/elvish.md)
- [nushell](/start/nushell.md)
- [xonsh](/start/xonsh.md)
- [tcsh](/start/tcsh.md)

## 在 Windows 及 Powershell 上安装

我们提供 [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat) 批处理脚本下载, 双击即可触发安装。

同时, 也可以在 Powershell 下调用：

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- 详细文档：[windows 安装](/start/windows.md)、[powershell 专题文档](/start/powershell.md)

## 采用系统包管理安装

### Homebrew (macOS & Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

x-cmd 已正式进入 [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) —— 由 Homebrew 团队为 macOS 和 Linux 维护并分发预编译 bottle，无需本地编译。

::::ol
:::li 运行命令进行安装
```sh
brew install x-cmd
```
:::
:::li 安装成功后，在当前用户环境下激活 <sup><Link href="/start/system-installation#%E5%BD%93%E5%89%8D%E6%94%AF%E6%8C%81%E7%9A%84%E7%B3%BB%E7%BB%9F%E5%8C%85%E7%AE%A1%E7%90%86%E5%99%A8"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

x-cmd 已通过 [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644) 申请进入 Debian 官方仓库。在此，特别感谢 [Benj. Mako Hill](https://mako.cc/)（Debian Developer）帮忙审阅并提供建议。

目前申请仍在推进中，当前进展如下：

1. 生成符合 Debian 政策的 `.deb` 包，并托管到评审者可访问的位置。此步骤已完成，构建产物见 [GitHub Releases](https://github.com/x-cmd/x-cmd/releases)。

2. 搭建带 GPG 签名和 Release 元数据的官方 APT 源。仓库骨架 [`x-cmd/deb`](https://github.com/x-cmd/deb) 已就绪，GPG 签名正在补充中。

如果你熟悉 Debian 打包流程，欢迎在 ITP 上协助审核、测试，或推荐 Sponsor —— 在 [bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644) 上回复即可，**感谢每一位帮 x-cmd 进入主流发行版的开发者**。

x-cmd deb 包使用以及打包过程详见 [x-cmd.com/deb](https://x-cmd.com/deb/)。

#### 官方 APT 源（推荐）

::::ol
:::li 添加源
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li 更新源并安装
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::


#### 直接下载 .deb

不便添加源时，可从 GitHub Release 下载 `.deb`：

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

安装成功后激活：

```sh
x-cmd
```

### RPM (Fedora)

x-cmd 已通过 [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) 申请进入 Fedora 官方仓库。在此，特别感谢 Artur Frenszek-Iwicki（Fedora packager）帮忙审阅并提供建议。

目前申请仍在推进中，当前进展如下：

1. 完成符合 Fedora 政策的 `.rpm` 包，并经过多轮 review 迭代。最新提交的版本为 v0.10.10。

2. 在正式入仓前，已通过 Fedora 官方的 [COPR `x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd) 提供当前可用版本，覆盖 Fedora 44 / CentOS Stream 10 / Fedora rawhide。

如果你熟悉 Fedora 打包流程，欢迎在 Bugzilla 上协助 review，或推荐 Sponsor —— 在 [bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) 上回复即可，**感谢每一位帮 x-cmd 进入主流发行版的开发者**。

x-cmd RPM 包使用以及打包过程详见 [x-cmd.com/rpm](https://x-cmd.com/rpm/)。

#### 通过 COPR 安装（推荐）

COPR 是 Fedora 官方的第三方构建分发服务，由 Fedora 基础设施自动签名，无需额外信任配置：

::::ol
:::li 启用 COPR 源
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li 安装 x-cmd
```sh
sudo dnf install x-cmd
```
:::
::::

安装成功后激活：

```sh
x-cmd
```


### APK (Alpine)

x-cmd 已通过 [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) 申请进入 Alpine 官方仓库。在此，特别感谢 [@qaqland](https://gitlab.alpinelinux.org/qaqland) 和 [@Sertonix](https://gitlab.alpinelinux.org/Sertonix) 帮忙审阅并提供建议。

目前申请仍在推进中，当前进展如下：

1. 完成符合 Alpine 政策的 `APKBUILD`，并通过 CI 构建检查。

2. 搭建带 GPG 签名的官方 apk 源。仓库骨架 [`x-cmd/apk`](https://github.com/x-cmd/apk) 已就绪，签名在补充中。

如果你熟悉 Alpine 打包流程，欢迎在 MR 上协助 review，或推荐 Sponsor —— 在 [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) 上回复即可，**感谢每一位帮 x-cmd 进入主流发行版的开发者**。

#### 官方 apk 源（推荐）

x-cmd 已建立官方 apk 源 [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk)，源内只有一个架构无关包：

::::ol
:::li 添加源
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li 更新源并安装
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
源当前未启用 GPG 签名，因此安装需加 `--allow-untrusted`；签名上线后可去掉该选项。
:::

安装成功后激活：

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

x-cmd 当前发布在 [AUR](https://aur.archlinux.org/packages/x-cmd)，由 x-cmd 团队直接维护。长期目标是进入 Arch 官方仓库（`pacman` 直接安装），前提是找到一位 Trusted User 或 Developer 愿意 sponsor。

目前进展如下：

1. AUR 包持续维护，跟随 x-cmd 发布同步更新。

2. Arch 社区判断一个 AUR 包是否成熟到能晋升官方仓库，看两个信号：AUR 投票数（一般 10 票以上会开始吸引 TU/Dev 关注）和是否有 TU/Dev 愿意 sponsor。

如果你装过 x-cmd，欢迎在 [AUR 页面](https://aur.archlinux.org/packages/x-cmd) 点个 Vote；如果你认识 Arch 的 TU 或 Developer，也欢迎推荐 x-cmd。**感谢每一位帮 x-cmd 进入主流发行版的开发者**。

::::ol
:::li 运行命令进行安装
```sh
sudo yay -S x-cmd
# or
sudo paru -S x-cmd
```
:::
:::li 安装成功后，在当前用户环境下激活 <sup><Link href="/start/system-installation#%E5%BD%93%E5%89%8D%E6%94%AF%E6%8C%81%E7%9A%84%E7%B3%BB%E7%BB%9F%E5%8C%85%E7%AE%A1%E7%90%86%E5%99%A8"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## 其它安装方法

::::ul
:::li Docker 容器
在没有预装 `curl` 或 `wget` 的精简 Linux 容器环境中，可以使用：

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- 参考：[Docker 模块文档](/mod/docker.md)
:::

:::li SSH 远程安装
通过 scp 将 x-cmd 的 all-in-one 安装包投送到远程服务器的用户目录中, 并触发解压和自动配置。

- 参考：[内网离线安装](/start/airgap.md)
:::
::::

## 其它系统包管理器

| 包管理器 | 状态 | 追踪 |
|---------|------|------|
| apt | 审核中 | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | 审核中 | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | 审核中 | [Arch AUR 页面](https://aur.archlinux.org/packages/x-cmd) |
| dnf | 审核中 | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## FAQ

### Q: 如何更新 x-cmd？

使用 `x upgrade` 命令：

```bash
x upgrade
```

或者再次运行安装脚本：

```bash
eval "$(curl https://get.x-cmd.com)"
```

升级过程不会删除旧版本的 x-cmd，也不会影响其他已打开的 shell 环境。详见 [升级文档](/start/upgrade.md)。


### Q: 如何卸载 x-cmd？
运行：

```bash
x uninstall self
```

这会删除 `~/.x-cmd.root` 目录并清除 shell 配置文件（如 `~/.bashrc`）中的 x-cmd 加载命令。

卸载前请确保没有活跃的进程在调用 x-cmd。详见 [卸载文档](/start/uninstall.md)。

