---
url: /start/cli-aficionados.md
---

# 关于 x-cmd

`x-cmd`（读作"x command"）是采用 `POSIX shell` 编写的**命令行工具集和库**，旨在帮助用户在命令行以更高效、舒适的方式完成任务。

`x-cmd` 内部以 [mod (模块)](/mod/.md) 方式组织代码，对外通过 `x <mod>` 命令调用不同功能模块，如 [`x ip`](/mod/ip.md) 命令调用获取 `ip` 信息相关功能。

## 主要模块

::::ul
:::li 优化传统命令工具
对传统命令工具进行包装，使其更易用并提供更易读的输出，如 [`x ping`](/mod/ping.md)、[`x cd`](/mod/cd.md)、[`x apt`](/mod/apt.md)、[`x git`](/mod/git.md)
:::

:::li 包管理器
无需 `root` 权限即可使用的[包管理器](/pkg/get-started.md)，采用 `POSIX shell` 和 `awk` 实现，以轻量且安全的方式获取并使用第三方开源软件工具（如 [`node`](/pkg/node.md)、[`fzf`](/pkg/fzf.md)、[`nvim`](/pkg/nvim.md)）
:::

:::li 轻量脚本 CLI
集成命令行常用功能，以更轻量、高效的方式提供，如 [`x theme`](/mod/theme.md)、[`x tldr`](/mod/tldr.md)、[`x ws`](/mod/ws.md)、[`x openai`](/mod/openai.md)
:::
::::

## 作为命令行工具集

在命令行交互场景中，`x-cmd` 是"命令行宇宙"的"无限手套"，模块就像是一颗颗"无限宝石"：

::::ul
:::li x theme
美化命令行，提供 130 多种命令行提示符主题、`symbol` 特性、`emoji` 特性和 `transient` 功能

![x theme](/image/start/other-theme.webp)
:::

:::li x advise
补全残缺命令，使用 `Tab` 键获取命令补全项和相应建议

![x advise](/image/start/other-advise.cn.webp)
:::

:::li x install / x pkg
下载安装第三方软件工具，提供 1000 个软件工具的安装方法

![x install](/image/start/other-install.cn.webp)
:::

:::li AI 模块
`x openai` 等模块拥有对 `openai` 等 `LLM` 的访问能力，如在命令行使用 `ChatGPT` 提供的服务

![@gpt](/image/start/other-gpt.cn.webp)
:::
::::

## 作为 Shell 的工具库

`x-cmd` 可用作 `POSIX shell` 的工具库，提供现代脚本重要但欠缺的功能：

- 采用 `x jq` 和 `x yq` 模块自动下载 `jq`、`yq`，以对环境影响最小的情况下处理从 Web API 获取的 json/yml 数据
- 采用 `x ui` 模块提供的交互式 Terminal UI 部件，以最小依赖增强脚本交互体验

::: warning v1 前不建议作为库使用
- **当前开发重点是应用模块**。打算快速积累应用模块实践经验，理清需求和设计要素平衡，不断打磨 `x-cmd` 作为库的接口和设计
- **v1 之前不保证库的向前兼容性**。虽然会尽量保证文档中已公开模块的向前兼容性，但最终为保证 `v1` 简洁和用户体验，会不断精简和调整库接口
- 还在实践中摸索在多种 `POSIX shell` 上最佳库函数的调用方式，将基于性能、当前主流硬件性能、使用场景等因素做平衡性调整
:::

## x-cmd 与原生命令

对于传统命令工具和原生命令（如 `ping`），`x-cmd` 对应的模块并非替代关系，而是**增强**，就像钢铁侠与托尼：

- `x-cmd` 模块专注于提升原生命令常用功能（约占 20%）的使用体验，不会（也不需要）封装原生命令的所有功能
- 系统级安装的原生命令通常优先考虑**稳定性**，`x-cmd` 模块更侧重提供便捷的**交互和用户体验**
- 对于原生命令不方便集成的功能，`x-cmd` 能以 `shell` 脚本优势，按需下载第三方软件工具并扩展其功能

以 `x docker` 模块为例：
- `x docker` 命令可以执行所有 `docker` 子命令，模块增强主要聚焦于镜像、容器、网络和日志等常用功能
- `x docker` 提供更丰富的可视化增强，如 `x docker ps` 通过交互式 APP 在命令行查看和管理 `docker` 容器
- 常用命令有更短的别名，例如 `x docker` 可简写为 `xd`、`x docker image` 可简写为 `xd img`

## 安全与隐私

::::ul
:::li 代码公开透明
使用 `shell` 和 `awk` 实现，每一行代码都可以被审查和验证
:::

:::li 包来源可靠
pkg 体系的包由 `x-cmd` 团队从官方源确认，并经过转包处理，最大限度减少潜在安全问题
:::

:::li 优先使用 Container 沙盒
优先选择将应用和服务隔离在沙盒环境中，减少风险并增强安全性
:::

:::li 安全的权限控制
优先选择使用如 `Deno`、`WASM` 等内建权限控制机制的技术，保障执行环境安全性
:::

:::li 最小化数据共享
设计的服务在收集、传输和处理数据时，仅限于使用和共享绝对必要的信息。例如使用 MAC 地址查询服务时，仅上传设备 MAC 地址的前十位
:::
::::

## 最后

`x-cmd` 团队以 `Unix` 哲学为指导，目标是将 `x-cmd` 打造成安全、透明、强大且有趣的工具集合。

`x-cmd` 起始于 `bash`，以 `shawk` 成形，并与现代化脚本生态、开源二进制工具、云服务、AI/LLM 水乳交融。立足 `Unix/POSIX` 环境，`x-cmd` 终将成为开源自由开发者的无限手套，集众智于股掌，为想象力和创造力披荆斩棘，开拓无限可能。

- 快速安装: `eval "$(curl https://get.x-cmd.com)"`
- 更详细的安装介绍: [start/install](/start/.md)
- 期待在 `Github` 上星标或向朋友推荐 `x-cmd`
