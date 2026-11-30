---
url: /start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## 概述

tcsh 是具有可编程命令行 completion、命令行编辑等功能的 C shell。x-cmd 工具集已引入 tcsh 以增强其功能和用户体验。

## 安装 x-cmd

::::ol
:::li 使用 curl
通过 curl 下载并在 tcsh 中安装 x-cmd：

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li 使用 wget
通过 wget 下载并在 tcsh 中安装 x-cmd：

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li 已安装 x-cmd 的激活
如果已安装 x-cmd，但在 tcsh 找不到相关命令，请运行以下命令进行激活：

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

## FAQ

:::details 支持情况 {open}
**支持的系统/环境：** Linux、MacOS、WSL、Cygwin、MSYS2（如 Gitbash）

**x-cmd 提供的工具：**
- [常用命令封装](/mod/zuz.md)：cd、ip、ps、tar、apt、brew 等，比原生命令更智能
- [轻量包管理工具](/pkg/.md)：使用 shell 和 awk 实现，可快速获取常用软件
- [实用网站 CLI](/mod/cht.md)：github.com、cht.sh 等 API 封装
- [AI 工具](/mod/openai.md)：ChatGpt/Gemini/Jina.ai 等的 CLI

**注意**：上述支持仍处于 Beta 功能阶段。
:::
