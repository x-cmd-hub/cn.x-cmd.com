---
url: /mod/scoop/cookbook-1.md
---

# x scoop - 增强 Scoop 用户体验

## 介绍

`x scoop` 是一个基于 Scoop 的增强型 Windows 包管理工具。Scoop 本身是一个功能强大的包管理器，类似于 Linux 上的 apt 或 yum，但 `x scoop` 在其基础上进行了改进，使其更加易用和高效。

## 主要特点

::::ul
:::li 自动下载
`x scoop` 简化了 Scoop 的安装、更新和卸载流程，无需在不同的终端之间切换
:::

:::li 效率提升
集成了 `scoop-search`，显著提升了软件搜索速度，极大改善用户体验
:::

:::li 镜像设置
一键设置国内镜像 (例如 Gitee)，加速下载速度，尤其适用于中国大陆用户
:::

:::li 强大的补全功能
提供了智能的命令补全，方便用户快速输入命令
:::

:::li 代理支持
方便地配置和使用网络代理，突破网络限制
:::

:::li 多功能扩展
提供了丰富的子命令，例如 `x scoop qs` (快速搜索)、`x scoop ls` (列出已安装应用)、`x scoop config` (配置管理) 等
:::

:::li DuckDuckGo 搜索集成
方便地使用 DuckDuckGo 搜索 Scoop 相关的资料
:::

:::li AI 辅助搜索
结合 AI 模块，对搜索结果进行总结和筛选，提供更精准的信息
:::
::::

## 快速上手

### 安装

首先，你需要安装 Scoop。  具体的安装方法请参考 Scoop 的官方文档。安装完成后，你就可以开始使用 `x scoop` 了。

### 基本用法

以下是一些常用的 `x scoop` 命令：

::::ul
:::li 安装软件
`x scoop install <软件名>` 例如：`x scoop install 7zip`
:::

:::li 更新软件
`x scoop update <软件名>` 或者 `x scoop update` 更新所有软件
:::

:::li 卸载软件
`x scoop uninstall <软件名>`
:::

:::li 列出已安装软件
`x scoop ls` 或 `x scoop list`
:::

:::li 搜索软件
`x scoop search <关键词>` 或使用更快的 `x scoop qs <关键词>`
:::

:::li 查看软件信息
`x scoop info <软件名>`
:::

:::li 列出所有可安装软件
`x scoop la`
:::

:::li 管理镜像
`x scoop mirror set gitee` (设置 Gitee 镜像)
:::

:::li 配置代理
`x scoop config proxy http://your_proxy:port`
:::

:::li 启用/禁用 aria2
`x scoop aria2 enable`/`x scoop aria2 disable`
:::

:::li 使用 DuckDuckGo 搜索
`x scoop : <关键词>` (例如: `x scoop : 7zip`)
:::

:::li 使用 AI 辅助搜索
`x scoop :: <关键词>` (例如: `x scoop :: bucket`)
:::
::::

### 高级用法

#### 使用配置文件

`x scoop` 支持配置文件，你可以通过 `x scoop config` 命令来管理配置，例如设置代理、镜像等。

#### 使用不同的 Bucket

Scoop 支持多个 Bucket (软件源)，你可以通过 `x scoop bucket add <bucket>` 添加新的 Bucket，然后从新的 Bucket 中安装软件。例如：`x scoop bucket add extras`

#### 执行原生 Scoop 命令

如果你需要执行 Scoop 的原生命令，可以使用 `x scoop -- <scoop 命令>`。例如：`x scoop -- bucket list`

## 示例

::::ul
:::li 使用 Gitee 镜像安装 7zip
```bash
x scoop mirror set gitee
x scoop install 7zip
```
:::

:::li 使用代理安装软件
```bash
x scoop config proxy http://127.0.0.1:1080
x scoop install git
```
:::

:::li 快速搜索 VSCode
```bash
x scoop qs vscode
```
:::

:::li 使用 DuckDuckGo 搜索 Scoop buckets
```bash
x scoop : bucket
```
:::

:::li 使用 AI 总结 Scoop buckets 信息
```bash
x scoop :: bucket
```
:::
::::

## 总结

`x scoop`  极大地简化了 Scoop 的使用，并提供了许多额外的功能，提高了效率和用户体验。  无论是新手还是老手，都能从中受益。  更多信息，请访问 [x-cmd 官网](https://x-cmd.com)。
