---
url: /mod/font/cookbook-3.md
---

# 系统包管理器中的字体

有些时候, 可能不方便安装 x-cmd, 但用户仍可以在目标主机采用包管理器安装字体.

## brew -- 适用 macOS, Linux (通过 Linuxbrew)

brew 的字体包一般以 `font-` 开头，并且通常位于 `homebrew/cask-fonts` 这个 Cask 仓库中。

**搜索字体**

要搜索所有可用的字体包，可以使用：

```bash
brew search font-
```

或者，如果你知道字体名称的一部分，例如 `fira-code`：

```bash
brew search font-fira-code
```

**安装字体**

安装 Fira Code Nerd Font：

```bash
brew install font-fira-code-nerd-font
```

安装 Noto Sans CJK：

```bash
brew install font-noto-sans-cjk
```

安装 Hack Nerd Font：

```bash
brew install font-hack-nerd-font
```

## apt -- 适用 Debian, Ubuntu, Kali 等系列发行版

`apt` 是 Debian 及其衍生发行版（如 Ubuntu, Kali Linux, Mint）的包管理器。字体包通常以 `fonts-` 开头。

**更新包列表**

在搜索和安装之前，建议先更新本地的包列表：

```bash
sudo apt update
```

**搜索字体**

要搜索字体，可以使用 `apt search` 命令。例如，搜索所有字体包：

```bash
apt search fonts-
```

搜索特定的字体，例如 `fira` 或 `noto`：

```bash
apt search fonts-fira
apt search fonts-noto
```

**安装字体**

安装 Fira Code 字体：

```bash
sudo apt install fonts-firacode
```

安装 Noto CJK 字体（包含中日韩字符）：

```bash
sudo apt install fonts-noto-cjk
```

安装 Powerline 字体（常用于终端美化）：

```bash
sudo apt install fonts-powerline
```

**Nerd Fonts 注意事项**

官方的 Debian/Ubuntu 仓库中可能不直接提供所有最新的 Nerd Fonts。你可能需要：
1.  安装 `fonts-hack-ttf` 或 `fonts-fira-code` 等基础字体，然后手动下载 Nerd Font 补丁版本。
2.  添加第三方 PPA (Personal Package Archive)，例如 `ppa:rael-gc/ubuntu-fonts` (请自行验证其安全性)。
3.  直接从 Nerd Fonts GitHub 仓库下载并手动安装（推荐方式，最灵活）。

## apk -- 适用 Alpine Linux

`apk` 是 Alpine Linux 的包管理器，以其轻量级和安全性著称。

**更新包列表**

在搜索和安装之前，建议先更新本地的包列表：

```bash
sudo apk update
```

**搜索字体**

要搜索字体，可以使用 `apk search` 命令。例如：

```bash
apk search font-
```

搜索特定的字体，例如 `noto`：

```bash
apk search font-noto
```

**安装字体**

安装 Noto 字体：

```bash
sudo apk add font-noto
```

安装 Fira Code 字体（如果可用）：

```bash
sudo apk add font-fira-code
```

**Nerd Fonts 注意事项**

Alpine Linux 的官方仓库中直接提供的 Nerd Fonts 较少。通常需要：
1.  手动下载 Nerd Fonts 并将其放置在 `/usr/share/fonts/TTF/` 或 `/usr/local/share/fonts/` 等目录中。
2.  运行 `fc-cache -fv` 更新字体缓存。

## pacman -- 适用 Arch Linux, Manjaro, EndeavourOS 等系列发行版

`pacman` 是 Arch Linux 及其衍生发行版（如 Manjaro）的包管理器。

**更新包列表**

在搜索和安装之前，建议先同步本地的包数据库：

```bash
sudo pacman -Sy
```

**搜索字体**

要搜索字体，可以使用 `pacman -Ss` 命令。例如：

```bash
pacman -Ss font
```

搜索 Nerd Fonts：

```bash
pacman -Ss nerd-font
```

**安装字体**

安装 Fira Code 字体：

```bash
sudo pacman -S ttf-fira-code
```

安装 Noto CJK 字体：

```bash
sudo pacman -S noto-fonts-cjk
```

安装常用的 Nerd Fonts (例如 Hack Nerd Font)：

```bash
sudo pacman -S ttf-hack-nerd
```

安装 Nerd Fonts 符号（如果需要单独的符号字体）：

```bash
sudo pacman -S ttf-nerd-fonts-symbols
```

**AUR (Arch User Repository) 注意事项**

许多最新的或不常用的 Nerd Fonts 可能在官方仓库中找不到，但可以在 AUR 中找到。安装 AUR 包通常需要一个 AUR 助手（如 `yay` 或 `paru`）。

例如，使用 `yay` 安装 Fira Code Nerd Font：

```bash
yay -S ttf-fira-code-nerd
```

## scoop -- 适用 Windows

`scoop` 是 Windows 上的一个命令行安装器，类似于 macOS 上的 Homebrew。它通过 "buckets" 来组织软件包。

**安装 Scoop (如果尚未安装)**

在 PowerShell 中运行：

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # 仅需运行一次
irm get.scoop.sh | iex
```

**添加字体 Bucket**

Scoop 的字体通常位于 `nerd-fonts` 或 `extras` 等 bucket 中。首先需要添加这些 bucket：

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**搜索字体**

要搜索字体，可以使用 `scoop search` 命令。例如：

```powershell
scoop search font
```

搜索 Nerd Fonts：

```powershell
scoop search nerd-font
```

**安装字体**

安装 Fira Code Nerd Font：

```powershell
scoop install fira-code-nerd-font
```

安装 Hack Nerd Font：

```powershell
scoop install hack-nerd-font
```

安装 Noto Fonts (可能在 `extras` bucket 中)：

```powershell
scoop install noto-fonts
```

**提示**

*   `scoop` 安装的字体通常会自动注册到 Windows 字体目录中。
*   安装后，你可能需要重启终端或应用程序才能看到新安装的字体。
*   `scoop` 提供了非常方便的方式来管理 Windows 上的字体，特别是 Nerd Fonts。


