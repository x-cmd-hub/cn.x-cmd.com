---
url: /mod/get-started.md
---

# 什么是 x-cmd 的 mod（模块）

在 **X-CMD** 中，功能被组织为**模块（mod）**。每一个模块都代表一个独立的功能单元，具备相对清晰的输入与输出，用户无需关注其内部实现逻辑，只需通过简单直观的调用方式即可使用。例如：

```bash
x path   # 打开 X-CMD 提供的 PATH 管理 TUI 工具
x ip     # 获取本地与公网 IP 地址
x ascii  # 查看 ASCII 编码表
```

这种设计使得用户能够像“积木”一样灵活组合模块，快速构建适合自身需求的工作流。

---

**无论是人还是 AI Agent，都可以通过 `x <mod>` 统一调用这些模块。这种设计在 AI 时代尤其重要：**

::::ul
:::li 人与 AI 的共同语言
传统 CLI 工具语法各异，参数习惯差别大，人记起来费劲，AI 生成命令时也容易出错。<br>
`x <mod>` 提供了一套人和 AI Agent 都能理解、都能使用的统一语法——同一条命令，人可以手敲，AI 也可以生成和执行，协作不需要翻译。
:::

:::li 按需自动安装，零手动配置
AI Agent 执行任务时经常需要 jq、python、ffmpeg 等工具。如果没装，任务就断了。<br>
X-CMD 的模块在首次调用时自动下载对应工具，无需 root 权限，AI 不必关心"怎么装"，直接用。
:::

:::li 跨平台一致，不怕换环境
同一条 `x <mod>` 命令在 macOS、Linux、容器中行为一致。<br>
对 AI 来说，这意味着生成一次命令就能到处跑，不用为每个平台写不同的逻辑。
:::

:::li 开箱即用的能力矩阵
一行安装脚本，即可获得 100+ 模块覆盖的能力：云 API 调用、包管理、Git 操作、数据处理……<br>
AI Agent 拿到一台干净的机器，装上 X-CMD 就拥有了完整的工具链，不需要逐个安装配置。
:::
::::

## 模块分类与功能说明

X-CMD 提供的模块大致可以分为以下几类：

::::ul
:::li AI Agents 与大模型
在命令行中调用主流大模型、本地推理引擎，或直接运行 AI Agent 完成编码任务。

- **AI Agent**：[openclaw](/mod/openclaw), [claude](/mod/claude), [codex](/mod/codex)
- **云端大模型**：[openai](/mod/openai), [gemini](/mod/gemini), [moonshot](/mod/moonshot)
- **本地大模型**：[llmf](/mod/llmf), [ollama](/mod/ollama), [whisper](/mod/whisper)
:::

:::li 基础函数与封装
这类模块提供常用的 **shell/awk 基础函数**，便于脚本编写与日常开发。

- **字符串处理**：[str](/mod/str) 模块
- **测试断言**：[assert](/mod/assert) 模块
:::

:::li 系统命令增强
对现有的系统工具进行补充与改造，使其更直观、更易用。

- **包管理增强**：[apt](/mod/apt), [apk](/mod/apk), [dnf](/mod/dnf), [pacman](/mod/pacman), [brew](/mod/brew)
- **系统工具增强**：如 [ps](/mod/ps), [id](/mod/id)
- **压缩与解压缩**：[z/uz](/mod/zuz)
:::

:::li 命令行工具下载与增强
X-CMD 提供一套统一的机制来获取并扩展已有工具：

- **基于 pkg 的增强**：如 [jq](/mod/jq), [python](/mod/python), [ffmpeg](/mod/ffmpeg)
- **基于官方脚本的增强**：如 [asdf](/mod/asdf), [brew](/mod/brew)
:::

:::li 轻量级云服务 Client
通过 shell/awk/curl 实现的轻量化客户端，用于快速调用云服务或 API。

- **代码托管**：[GitHub](/mod/gh), [Gitee](/mod/gt), [GitLab](/mod/gl)
- **云服务**：[gddy](/mod/gddy) for GoDaddy, [bwh](/mod/bwh) for Bandwagon
- **SaaS/数据服务**：[shodan](/mod/shodan), [hn](/mod/hn), [cht](/mod/cht), [tldr](/mod/tldr)
:::

:::li 面向开发、测试与运维的模块
这些模块面向专业用户，覆盖从环境管理到终端美化等多个层面：

- **开发类**：[git](/mod/git), [gitconfig](/mod/gitconfig), [githook](/mod/githook)
- **环境管理**：无特权安装包管理工具 [pkg](/pkg/), [env](/mod/env)
- **运维与美化**：面向多服务器环境的终端主题模块 [theme](/mod/theme)
- **辅助工具**：[ascii](/mod/ascii)
:::
::::
