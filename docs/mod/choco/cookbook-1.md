---
url: /mod/choco/cookbook-1.md
---

# x choco - 使用 Chocolatey 简化 Windows 软件包管理

##  简介

`x choco` 模块是为 Windows 系统开发者和管理员设计的命令行工具，它利用强大的 Chocolatey 包管理器，简化了 Windows 软件的安装、更新和卸载过程。  `x choco`  在 WSL2 或 Git Bash 等环境中运行，无需切换到 PowerShell，提高了工作效率。


## 主要功能

`x choco` 提供了以下核心功能：

::::ul

::: li **便捷的软件包安装**
使用 `install` 安装包；支持 Chocolatey 源，也支持本地 `nuspec` / `nupkg`。

```bash
# 从 Chocolatey 源安装软件包
x choco install <package_name>

# 从本地 nuspec 文件安装
x choco install <path/to/nuspec>

# 从本地 nupkg 文件安装
x choco install <path/to/nupkg>
```
:::

::: li **高效的软件包卸载**
使用 `uninstall` 卸载已安装的包。

```bash
# 卸载单个软件包
x choco uninstall <package_name>

# 卸载多个软件包
x choco uninstall <package_name1> <package_name2> ...

# 卸载所有软件包 (谨慎使用!)
x choco uninstall all
```
:::

::: li **代理配置**
`x choco proxy` 可配置 HTTP/HTTPS 代理，便于内网或跨境网络环境使用。

```bash
# 配置代理 (示例)
x choco proxy --http-proxy http://your_proxy:port --https-proxy http://your_proxy:port
```
:::

::: li **管理员权限运行**
部分操作需提升权限，可用 `x choco admin` 在管理员上下文中执行子命令。

```bash
# 以管理员权限安装软件包
x choco admin install <package_name>
```
:::

::: li **透传原生 choco**
`x choco -- <choco_command>` 直接调用官方 `choco`，保留全部高级用法。

```bash
# 执行原生 choco search 命令
x choco -- search <keyword>
```
:::

::::


##  高级用法

###  配置文件

(此处可以补充关于配置文件的说明，例如如何配置默认源，以及如何管理多个配置文件以适应不同的环境。)


###  补全提示

`x choco` 提供了命令补全功能，方便用户快速输入命令和参数。 (此处可以补充关于如何启用补全提示的说明。)


##  示例

以下是一些 `x cht` 的使用示例：

::::ul

::: li 安装 Git

```bash
x choco install git
```
:::

::: li 卸载 Node.js

```bash
x choco uninstall nodejs
```
:::

::: li 搜索包含 "python" 的软件包

```bash
x choco -- search python
```
:::

::: li 以管理员权限更新 Chocolatey

```bash
x choco admin upgrade chocolatey
```
:::

::::


##  总结

`x choco` 模块通过简化 Chocolatey 的使用，极大地提升了 Windows 系统软件包管理的效率。  它易于使用，功能强大，是 Windows 开发者和系统管理员的理想工具。  请访问 [https://x-cmd.com](https://x-cmd.com) 获取更多信息。
