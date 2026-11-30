---
url: /start/design.md
---

# X-CMD 设计概述

X-CMD 是基于 **POSIX Shell** 与 **AWK** 开发的模块化命令行工具集，针对云时代的需求进行优化。
它内置了一个无需 Root 权限的 [包管理器](/pkg/.md)，可按需下载和集成开源二进制工具，扩展功能并提升性能。

X-CMD 的设计目标是：**增强命令行的能力，而非完全替代现有工具**，并通过灵活的模块化实现可扩展性。


## 核心功能增强


::::ul
:::li 增强传统命令
封装扩展常用 POSIX 命令：
- [`x uname`](/mod/uname.md) - 美化输出，提升可读性
- [`x cd`](/mod/cd.md) - [cd 模块](/mod/cd.md)，增强目录切换，支持快速跳转
:::
:::li 按需下载工具
内置包管理器整合常用场景：
- [`x jq`](/mod/jq.md) - 结合 [fzf](/pkg/fzf.md) 提供交互式 JSON 处理
:::
:::li 云服务与 AI 接入
利用 `curl` 封装实现云服务访问：
- [`x gh`](/mod/gh.md) - [gh 模块](/mod/gh.md)，GitHub 管理，友好 UI
- [`x gl`](/mod/gl.md)、[`x gt`](/mod/gt.md)、[`x cb`](/mod/cb.md) - [gl 模块](/mod/gl.md)、[gt 模块](/mod/gt.md)、[cb 模块](/mod/cb.md)，GitLab、Gitee、Codeberg
- [`x tldr`](/mod/tldr.md) - [tldr 模块](/mod/tldr.md)，快速查询命令示例
- [`x openai`](/mod/openai.md)、[`x gemini`](/mod/gemini.md) - [openai 模块](/mod/openai.md)、[gemini 模块](/mod/gemini.md)，LLM 接入
:::
::::


## 案例分析：tping 模块

[tping 模块](/mod/tping.md) 是 X-CMD 设计理念的典型示例。

### 模块结构
`tping` 分为三个部分：
1. **数据采集（run）**：使用 `curl` 获取 Telnet 连接数据，处理错误，并支持替代下载。
2. **数据解析（parse）**：用 AWK 处理数据，统一格式，兼容不同平台。
3. **数据可视化（vis）**：支持 CSV、TSV、JSON、热图、条状图等格式，方便用户分析。

详细实现见：[tping 源码](https://github.com/x-cmd/x-cmd/tree/main/mod/tping)。

### POSIX SHELL 效率不行 ? 为何用 shell/awk 方案 ? 为什么不用 Rust/Go 开发 ?

许多人会质疑 shell/awk 的效率，但对于 `tping` 这样的工具而言，性能瓶颈主要在于网络连接的建立速度，而非数据处理。awk 处理的数据量通常很小，其性能开销在现代计算机上可以忽略不计。

而相比编译型语言, shell/awk 有其它的优势:

- 二进制文件受限于指令集架构和系统依赖库，需要针对不同的系统/指令集/依赖库进行分发，而 shell/awk 代码几乎可以在所有系统上运行。
- 在部署的目标平台上, 相较可执行的二进制文件, 文本代码更为透明, 便于让用户了解, 因此更容易发现篡改, 也方便修改参数, 甚至可以即时修改代码以调整行为。

#### 为什么不用 JS/TS/Python 等脚本语言开发

- **预装率低：**  shell/awk 通常是操作系统自带的，而 JavaScript/TypeScript/Python 需要额外安装。
- **启动时间长：**  这三者的运行时环境启动时间比 shell/awk 长，在一些需要快速响应的场景中可能成为瓶颈。
- **兼容性问题：** Python 和 JavaScript 的运行时在 musl 系 Linux 上兼容性较差。
- **文本处理效率：** awk 在文本处理方面效率很高。


## 多语言策略

X-CMD 核心为 Shell/AWK，但并非局限于此。
针对不同场景，X-CMD 会选择最合适的语言实现：
- 二进制工具：通过 [pkg](/pkg/.md) 下载运行。
- 复杂场景：如 HTML 清理使用 Deno（TypeScript），以保证正确性和效率。
- 模块开发：结合 Shell/AWK 和其他语言，平衡性能与可维护性。

### 示例
`x html clean` 使用 Deno，因为：
- 正则处理存在局限性。
- HTML 数据量大，需要高效处理。
- Deno 提供更好的运行时安全性。


## X-CMD 作为 Shell 工具库：为现代 SHELL 脚本提供缺失的功能

X-CMD 也是一个现代 Shell 工具库，提供：
- JSON/YAML 解析能力。
- 终端 UI 组件。
- 一致的命令调用接口。

> 注意：v1 之前不保证接口完全稳定，推荐关注模块使用而非直接依赖库接口。


## 设计原则

X-CMD 模块设计遵循三大原则：

::::ul
:::li UI 化
增强命令交互体验，如 [`ps`](/mod/ps.md)、[`docker`](/mod/docker.md)
:::
:::li AI 化
集成 LLM，提供智能化交互，详见 [AI-LLM](/start/ai-llm.md)
:::
:::li 持续探索
不断优化命令和模块
:::
::::


## 核心组件

### 轻量包管理器 [pkg](/pkg/.md)
支持安装：
- 常用 CLI 工具（jq, busybox, ffmpeg 等）
- 现代 CLI（yq, exa, bat 等）
- 各种运行时（python, node, java 等）
- 各类应用和工具
已收录约 570 个工具，并持续更新，充分考虑中国地区的网络环境，所有资源均在中国和国际地区进行托管，确保一致的用户体验。

### 云服务和 AI CLI

::::ul
:::li Git 平台 CLI
- [`gh`](/mod/gh.md) - GitHub CLI，比官方 Go 版本更小、功能更强
- [`gt`](/mod/gt.md) - Gitee 支持
- [`gl`](/mod/gl.md)、[`cb`](/mod/cb.md) - GitLab、Codeberg（已完成，待测试发布）
:::
:::li AI 模块
- [`openai`](/mod/openai.md)、[`gemini`](/mod/gemini.md) - LLM 访问
- [`txt`](/mod/txt.md)、[`tran`](/mod/tran.md)、[`co`](/mod/co.md) - 命令行流程整合
:::
:::li 公有云 API CLI
开发中，需要大量测试后发布
:::
::::


### 常用命令增强

- [`x git`](/mod/git.md)、[`x githook`](/mod/githook.md)、[`x gitconfig`](/mod/gitconfig.md)
- [`x cd`](/mod/cd.md) - [cd 模块](/mod/cd.md)，类似 `autojump`、`z`，但使用 shell/awk 编写

### 其他模块

- [`x theme`](/mod/theme.md) - [theme 模块](/mod/theme.md)，轻量主题管理器，支持 bash/dash/ash/zsh
- [`x hub`](/mod/hub.md) - [hub 模块](/mod/hub.md)，脚本发布与部署平台（即将发布）
- [`x ws`](/mod/ws.md) - [ws 模块](/mod/ws.md)，项目环境管理工具，结合 [env](/mod/env.md)/[pkg](/pkg/.md)


## 增强，而非替代：与原生命令的协同

X-CMD 模块并非旨在完全替代原生命令，而是对其进行增强和补充。X-CMD 专注于提升常用功能的使用体验，并通过灵活的扩展机制，提供更便捷的交互和更强大的功能。

x-cmd 不会试图完全取代原生命令，原因如下：

- **功能并非完全覆盖:** 原生命令的每次版本更新都可能引入不兼容性。尽管 x-cmd 更新频率更高，但它并不会（也不需要）封装所有原生命令的功能。x-cmd 专注于提升常用功能（约占 20%）的使用体验，而非追求功能的完全复制。
- **无法完全替代原生命令的稳定性:** 系统级安装的原生命令通常优先考虑稳定性。x-cmd 则更侧重于提供更便捷的交互和用户体验增强，但这并不意味着它可以完全替代原生命令在稳定性方面的优势。

这里, 我们**以 [docker](/mod/docker.md) 模块为例:**

- `x docker` 可以执行所有 docker 子命令，但模块主要聚焦于镜像、容器、网络和日志等常用功能的管理。
- 对于这些常用场景，x-cmd 提供了更短的别名（例如 `img` 指向 `image`；在交互环境中，`x docker` 可简写为 `xd`）以及更丰富的可视化增强。
- 对于脚本场景，在同等条件下，原生 `docker` 命令仍然是首选。

**引入 `x docker` 的价值在于：**

1. **更友好的交互体验:** x-cmd 提供更短的命令、别名和可视化增强，简化了常用操作。
2. **缓解原生命令更新的压力:** 系统级安装的原生命令通常更新频率较低，以保证稳定性。x-cmd 可以更高频地更新，提供非必要的用户体验增强和脚本优化，而不会影响原生命令的稳定性。
3. **按需下载使用外部命令增强:** x-cmd 可以利用 shell 脚本的优势，方便地调用外部命令来扩展其功能。这些功能由于二进制大小限制，通常不便于直接集成到原生命令中。x-cmd 则可以按需下载相应的外部命令，实现功能增强。

总而言之，`x docker` 和 `docker` 是两个不同的工具，虽然在设计 `x docker` 的时候，我们非常重视概念对齐，并避免相同概念但不同实现所带来的混淆。即便如此，我们希望用户不要将其视为替代品 (drop-in replacement)。

同理，上述原则和思考可延伸到其他模块上，例如 `x git` <sup><code>xg</code></sup> 之于 `git`，`x lua` 之于 `lua`

## [支持我们](/start/support-us.md)

- X-CMD 是一个遵循 Unix 哲学的庞大且有趣的工具集合。
- 我的目标是将其打造成安全、透明、强大的工具集合。
- 它起始于 Bash，却以 shell/awk 成形，并与一系列现代化脚本生态、开源二进制工具、云服务、AI/LLM 水乳交融。
- 立足 Unix/Posix 环境，X-CMD 将会成为开源自由开发者的得力助手，集众智于一身，为想象力和创造力披荆斩棘，开拓无限可能。

现在，我们邀请大家：

- 快速安装: `eval "$(curl https://get.x-cmd.com)"`
- 更详细的安装介绍: [start/install](/start/.md)
- 请多多指教，[多多支持](/start/support-us.md)（向你的朋友推荐，点 star，购买我们的 Hub 服务）

感谢您的支持！
