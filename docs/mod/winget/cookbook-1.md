---
url: /mod/winget/cookbook-1.md
---

# x winget - 高效的 Windows 软件包管理器

## 介绍

`x winget` 模块为 Windows 操作系统的开发者和系统管理员提供了一种高效的软件包管理解决方案。它可以在 WSL2 或 Git Bash 等终端中运行，无需打开 PowerShell，即可方便地使用 `winget` 命令行工具安装、更新和卸载 Windows 程序。  `x winget`  简化了 Windows 软件包管理流程，提高了效率，让您更专注于开发任务。

## 主要功能

`x winget` 提供了以下主要功能：

::::ul
:::li 无缝集成
在 WSL2 或 Git Bash 等终端直接使用 winget 命令，无需切换终端
:::

:::li winget 命令集成
直接调用 winget 命令，快速安装、更新和卸载软件
:::

:::li 镜像源设置
针对中国大陆用户，内置了镜像源设置功能，一键切换到国内镜像源（例如 USTC），加速下载速度
:::

:::li 强大的自动补全
提供强大的命令和参数自动补全功能，提升用户体验
:::

:::li 代理设置
支持设置代理服务器，方便在受限网络环境下使用
:::

:::li 搜索功能
集成了 DuckDuckGo 搜索，方便查找软件信息。 提供两种搜索模式：
- `x winget : <关键词>`: 在 learn.microsoft.com 和 github.com/microsoft/winget-pkgs 上搜索关键词
- `x winget :: <关键词>`: 使用 DuckDuckGo 和 AI 模块，对搜索结果进行总结和筛选
:::
::::

## 快速上手

### 安装软件

使用 `install` 或 `add` 命令安装软件：

```bash
x winget install 7zip
```

这将使用 `winget` 安装 7-Zip。  您可以通过添加 `-i` 或 `--installed` 参数列出已安装的软件，`-a` 或 `--all` 参数列出所有可安装的软件。

### 管理镜像源

使用 `mirror` 命令管理 `winget` 的镜像源：

- 设置 USTC 镜像源：

```bash
x winget mirror set ustc
```

- 列出所有可用镜像源：

```bash
x winget mirror ls
```

- 显示当前镜像源：

```bash
x winget mirror current
```

- 取消设置的镜像源：

```bash
x winget mirror unset ustc  # 取消 USTC 镜像源
x winget mirror unset all   # 强制重置所有镜像源
```

### 设置代理

使用 `proxy` 命令设置 `winget` 的代理：

- 设置代理：

```bash
x winget proxy use http://127.0.0.1:8080
```

- 设置临时代理 (仅对当前 shell 有效):

```bash
x winget proxy try http://127.0.0.1:8080
```

### 列出已安装软件

使用 `ls` 或 `list` 命令列出已安装的软件：

```bash
x winget ls
x winget ls -i # 等同于 x winget ls --installed
```

使用 `la` 命令列出所有可安装的软件：

```bash
x winget la
```

### 使用 DuckDuckGo 搜索

使用 `:` 或 `::` 命令在 DuckDuckGo 上搜索相关信息：

- 简单搜索：

```bash
x winget : 7zip
```

- AI 辅助搜索：

```bash
x winget :: "winget source"
```

### 执行原生 winget 命令

使用 `--`  执行原生 `winget` 命令：

```bash
x winget -- search notepad++
```

## 总结

`x winget`  模块提供了一个简单易用且功能强大的界面，用于管理 Windows 软件包。 通过其提供的功能，您可以更高效地管理您的 Windows 系统软件。  更多信息，请访问 [https://x-cmd.com](https://x-cmd.com)。
