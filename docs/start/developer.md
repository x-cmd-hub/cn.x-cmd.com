---
url: /start/developer.md
---

# 给开发工程师的介绍

作为脚本开发爱好者，x-cmd 的目标一句话概括:

> 如何让我们编写的脚本，能够在不同环境下，快速部署运行。

## 需要解决的问题

::::ol
:::li 下载脚本
:::

:::li 安装运行时依赖
按需下载脚本语言环境，触发依赖库的安装，触发运行
:::
::::

如果延续采用 TypeScript/Node.js 或 Golang 来解决，相当轻松。事实上早期第一个版本采用 TypeScript 编写，实现了类似 npx 的功能。后因启动效率问题用 Go 重写。直到三年前，开始在 bash 和 posix-shell 探索可能的解决方案。经过三年摸索，x-cmd 终于成形。

## 如今的 x-cmd，基本上可以做到 asdf 的功能

::::ul
:::li 功能覆盖
asdf 功能（asdf = nvm + pyenv + sdkman + 各种语言环境管理器）
:::

:::li 技术差异
asdf 采用 bash 编写，x-cmd 采用兼容性更强的 posix-shell 和 awk。作为后发者，x-cmd 在加载和启动时间开销远远更小
:::

:::li 包数量
asdf 可安装工具（800+）相对 x-cmd（500+）更多。x-cmd 为保证下载源稳定和安全，直接对大部份工具进行重新打包和发布，工作量很大
:::

:::li 生态互补
x-cmd 提供 asdf 模块，asdf 用户可采用 asdf 模块直接使用 asdf 庞大生态。asdf 依赖 git，x-cmd 可在不方便全局安装 git 的环境自动在本地用户环境下载并安装 git，以最低入侵性原则使用
:::
::::

## git 增强

::::ul
:::li git 模块
提供 git 领域常用命令的增强 —— 例如从一个仓库永久性删除一个文件
:::

:::li gitconfig 模块
提供针对项目的声明式配置功能
:::

:::li githook
提供类似于 husky 的功能
:::

:::li CLI 工具
采用 sh/awk 实现轻量级但交互性极强的 [gh](/mod/gh.md)、[gt](/mod/gt.md) 等常用 git 服务 CLI
:::
::::

## AI/LLM

（待补充）

## 针对不同开发环境体系的增强

（待补充）

## 云服务 CLI 工具的快捷使用

（待补充）
