---
url: /start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## 概述

[PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4) 是微软开发的跨平台命令行界面和脚本语言环境。最初设计用于系统管理，现已扩展为通用工具，支持 Windows、macOS 和 Linux。本文介绍如何将 x-cmd 集成到 Windows 平台的 PowerShell 中。

## 安装 x-cmd

目前，在 `PowerShell` 中使用 x-cmd 需要通过 `Git-Bash` 调用。请确保系统已安装 Git Bash，且 x-cmd 已在 Git Bash 环境中正确安装。

::::ol
:::li 方式一：一键安装（推荐）
执行以下 PowerShell 命令，x-cmd 将自动下载、安装并配置：

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

这段命令会自动按需下载 Git Bash 和 x-cmd，并执行 `x pwsh --setup` 完成配置。
:::

:::li 方式二：使用 Git Bash 手动配置
在 Git Bash 中执行：

```bash
x pwsh --setup
```
:::
::::

:::info 重要提示：PowerShell 的执行策略
PowerShell 默认的执行策略可能为 Restricted，不允许运行任何脚本（包括配置文件），这会阻止 x-cmd 正常工作。

使用 `Get-ExecutionPolicy -List` 查看当前执行策略。推荐使用 `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` 设置执行策略，允许运行来自可信来源的脚本。

更多信息请参考 [PowerShell 执行策略](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4) 和 [Set-ExecutionPolicy 文档](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4)。
:::

## 主题定制

虽然 [x-cmd theme](/mod/theme.md) 只支持 POSIX shell，但可通过 [Oh My Posh](https://ohmyposh.dev/) 和 [starship](https://starship.rs) 让 PowerShell 拥有惊艳的视觉效果：

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd 的 [ohmyposh](/mod/ohmyposh.md) 和 [starship](/mod/starship.md) 模块提供主题预览和统一控制命令。安装激活后，PowerShell 启动时会自动加载主题，无需额外配置。

## `x pwsh --setup` 原理

`x pwsh --setup` 在 PowerShell 配置文件中添加：

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # boot up x-cmd.
```

这段代码在 PowerShell 启动时自动加载 `_index.ps1` 文件。可查看 [`x pwsh setup` 代码](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4) 和 [x-cmd 源码](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1) 了解更多细节。

:::info
`Set-ExecutionPolicy Bypass -Scope Process` 用于设置当前进程权限级别为 `Bypass`，确保脚本顺利执行。
:::

## FAQ

:::details 配置建议 {open}
如果使用 x-cmd 安装了其他工具（如 fzf, asdf），需要按照这些工具的要求在配置文件中进行额外配置，建议在 x-cmd 的启动代码**之后**添加自定义配置代码。
:::

:::details @命令的使用 {open}
由于 PowerShell 中 `@` 符号的特殊含义，x-cmd 的一些命令（如 `@gpt`, `@gemini`）在 PowerShell 环境已更改为 `a:gpt`, `a:gemini`。
:::

如有问题，欢迎到 [x-cmd 源码仓库](https://github.com/x-cmd/x-cmd) [反馈](/start/community.md)。
