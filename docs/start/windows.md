---
url: /start/windows.md
---

# 在 Windows 系统安装和使用 x-cmd

🎯 本文档介绍如何在 Windows 系统的 `WSL`、`Git-Bash`、`Cygwin`、`Mingw` 环境中安装和使用 `x-cmd`。

## 安装 x-cmd

:::::ol
::::li 方法一: 使用 shell 脚本安装（适合命令行用户）
适用于 WSL, Git-Bash（Git-For-Windows）, Cygwin, MinGw 环境，安装方式与 [Linux 上的安装方式](/start/linux.md)相同：

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- `x-cmd` 可在 `WSL1` 运行，但 `WSL1` 开发已停滞, 且 PKG 体系未针对 `WSL1` 适配。推荐在 `WSL2` 上使用
- `x-cmd` 针对 `Git-Bash` 进行了性能优化，但由于其机制，与 `WSL2` 相比仍存在一定的性能差异
:::
::::

::::li 方法二: 使用 `x-cmd.bat` 脚本安装（适合命令行新手）
[`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat) 是专为 Windows 用户准备的批处理脚本，无需管理员权限：

1. [下载 `x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat)
2. 双击运行，等待完成安装。安装完成后自动进入命令行界面
3. 首次安装后，`x-cmd.bat` 可作为快捷启动方式，建议放在桌面

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info 关于 Windows SmartScreen 的警告
- Windows SmartScreen 会拦截未知来源的内容，这是安全机制
- 从 x-cmd 官网（HTTPS）下载的 `x-cmd.bat` 代码开源并托管于 [GitHub](https://github.com/x-cmd/get/blob/main/x-cmd.bat)
- 我们正在寻求通过 Windows Screen 认证，目前需要手动允许绕过拦截
:::
::::

::::li 方法三: 使用 Powershell 脚本安装（适合 Powershell 用户）
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

该脚本将自动下载 `x-cmd.bat`, 执行安装并配置 `x pwsh --setup`。

:::warning 执行策略
- 为执行 PowerShell 脚本，可能需要调整执行策略：
- 查看当前策略: `Get-ExecutionPolicy -List`
- 修改策略以允许运行脚本: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- 参考：[PowerShell 执行策略](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4)、[Set-ExecutionPolicy 文档](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## 常见的安装问题

### 没有安装权限

如果是 Windows Powershell 用户，安装过程中可能遇到 Git for Windows 安装权限受限的问题：

1. 从 [gitbash 的发布页面](https://github.com/git-for-windows/git/releases/) 下载对应架构的安装包（如 Git-${version}-64-bit.tar.bz2），解压
2. 运行其中 `bin` 目录下的 `bash.exe`
3. 在打开的终端中运行 `eval "$(curl https://get.x-cmd.com)"` 完成安装

## 使用 x-cmd

### 在 Posix Shell (Bash, Zsh) 上

安装成功后, 欢迎阅读 [入门指南](/start/get-started.md) ~ 该指南将引导您快速掌握 x-cmd 的核心功能。

### 在 Non-Posix Shell (Fish, Elvish, Nushell, Xonsh) 上

安装成功后，运行对应命令以在打开目标 Shell 时自动加载 x-cmd：

```bash
x fish --setup
```

该命令会在 Fish 的加载文件中添加一行加载 x-cmd 的代码。

更多 Non-Posix Shell 文档：
- [fish](/start/fish.md)
- [elvish](/start/elvish.md)
- [nushell](/start/nushell.md)
- [xonsh](/start/xonsh.md)
- [tcsh](/start/tcsh.md)

## Windows 包管理器增强

x-cmd 提供以下模块改善包管理器体验：

::::ul
:::li [x scoop](/mod/scoop.md)
由 scoop 社区支持的开源工具管理器；提供软件快速搜索功能以及代理/镜像配置功能。
:::
:::li [x choco](/mod/choco.md)
老牌的 Windows 软件工具管理器。
:::
:::li [x winget](/mod/winget.md)
微软官方提供的软件工具管理器；提供软件快速搜索功能以及代理/镜像配置功能。
:::
::::

## WSL2 使用体验增强

### 在 WSL 环境中与 Windows 更好交互

- 如果识别到 WSL，桌面应用行为会使用 Windows GUI 应用: `x open <file|url>`, `x browse <file|url>` 会打开 Windows 的默认浏览器
- [pwsh模块](/mod/pwsh.md) 使用 PowerShell 来实现一些主机信息的获取和管理

### wslx 和 wslr 命令

从 v0.5.10 开始, 提供 `wslx` 与 `wslr` 以及 [wsl 模块](/mod/wsl.md) 改善 wsl 的使用：

```bash
# 在 wsl 环境中运行 x ls
wslx ls

# 在 wsl 环境中运行 jq, wslr 会加载 wsl 默认用户空间下的 binpath
wslr jq
```

## FAQ

:::details [限制软件安装情况下安装 x-cmd](#没有安装权限) {open}
如果用户环境在安装 x-cmd 过程中遇到 git for windows 安装被限制，请参考"没有安装权限"章节中的解决方案。
:::

:::details 为什么 x-cmd 不支持 Busybox-For-Windows？ {open}
当前 x-cmd 并不能直接在 **Busybox-For-Windows** 运行：
- `busybox for windows` 缺乏对部分系统文件的模拟
- 兼容会导致过度复杂的内部设计，降低工程质量
- 考虑用户实际使用场景以及 WSL2 已逐渐普及，暂时不作此技术方向上的开发
:::

:::details x-cmd 在 Windows 上的优化努力 {open}
1. 尽管 Git-Bash 有性能问题, 但 x-cmd 在 theme 等模块上做了适配，保证用户体验
2. WSL2 提供了近乎完美的 Linux 体验，x-cmd 在上面的运作效率良好
3. 为 Windows 用户提供 [pwsh](/mod/pwsh.md)、[scoop](/mod/scoop.md)、[winget](/mod/winget.md)、[choco](/mod/choco.md) 等模块
:::
