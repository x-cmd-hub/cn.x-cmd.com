---
url: /mod/claude/cookbook-1.md
---

# Claude Code 快速上手指南 - x claude 使用教程

本指南将帮助你在几分钟内了解 x claude 的常用功能，并快速上手使用 Claude Code，体验智能 AI 编程代理的功能。

## 一、零门槛！自动安装并启动 Claude Code

**你无需手动安装 Claude Code**。当你运行 x claude 命令时，x-cmd 会自动检测当前环境是否已经安装 Claude Code。
如果尚未安装，x-cmd 将自动为你下载安装并完成配置，全程无需手动操作，无需手动部署 Node.js 或处理依赖安装。

## 二、模型自由切换！接入 Claude、DeepSeek、Gemini、ChatGPT、Kimi、glm 等 AI 模型

### 接入 Claude 官方模型

Claude Code 默认使用 Anthropic 的 Claude 系列模型（如 Claude Sonnet 4.5、Claude Opus 4.1 等）。使用这些模型需要登录你的 Claude 账户。

- 登录方式：首次运行 x claude 时，系统会自动提示你登录。你可以选择以下任一方式：
    * Claude.ai 账户（推荐）：适合个人订阅用户。直接使用你的 Claude.ai 账号登录即可，无需额外配置。
    * Claude Console 账户：适合开发者和企业用户。通过 API Key 登录，按实际使用量计费，能提供更灵活的付费方式和更高的使用配额。

![1](/image/mod/claude.1_1.webp)

登录完成后，你的凭证将自动加密保存在本地。后续使用时无需重复登录，系统会自动读取已保存的凭证信息。

### 接入 DeepSeek/Gemini 等模型

除了 Cluade 系列模型，x claude 还支持接入其他 AI 模型作为 Claude Code 的后端驱动。

例如，你可以轻松将 Claude Code 切换为使用 DeepSeek 模型：
```bash
x deepseek init
x claude ds
```

![2](/image/mod/claude.1_2.webp)

执行以上命令后，Claude Code 将自动使用 DeepSeek 模型进行对话与编程辅助。同理，你也可以根据需要接入 Gemini、Kimi、Zhipu 等模型。

更多、更详细的模型接入方法请参考相应的文档：
- [接入 GLM 模型](/mod/claude/cookbook-2.md)
- [接入 DeepSeek 模型](/mod/claude/cookbook-5.md)

## 三、终端黑科技！在 Claude Code 对话中调用 x-cmd

Claude Code 内置了终端命令执行功能，你可以在对话中直接调用 `x` 命令执行系统操作或脚本。具体操作如下：

![3](/image/mod/claude.1_3.webp)

1. 在 Claude Code 的对话中使用 `!` 键进入 Bash 模式（Bash mode）。
2. 在对话框中继续输入你想执行的 `x` 命令（如 `x ip` 命令），按下回车后 Claude Code 会在终端环境中执行该命令，并将输出结果自动纳入对话上下文中，做进一步的分析、格式化或处理。

你也可以让 Claude Code 主动调用命令行来完成任务，例如在对话中提及 x-cmd：

```bash
> 使用 x-cmd 获取并分析网络接口信息
```

Claude Code 会根据指令生成，执行命令，并返回结构化结果。

## 四、扩展 AI 技能！用 x-cmd 管理 Claude Agent Skills

Claude Code 支持 Agent Skills 机制，能让你的 Claude Code 可以通过扩展 Skill 更好的处理特定复杂任务，比如遵循品牌规范撰写技术文档，执行高级数据分析、或依据最佳实践审阅代码。你可以通过 `x claude` 模块的 `skill` 命令来统一管理这些 Skill，以下是常见的用法示例：

1. 查询可用的专业技能（Skills）：你可以使用 `x claude skill ll` 命令，查询 **x-cmd 平台与社区**共享的 Agent Skills 列表。
2. 为 Claude Code 添加专业技能：确定需要的技能后，使用 `x claude skill use` 命令可从远程仓库或本地路径快速安装。

![4](/image/mod/claude.1_4.webp)

> 重要提示：完成安装后，请务必重启 Claude Code 以确保新的 Agent Skills 被成功加载和激活。

关于 `x claude skill` 的更多内容，请参阅以下文章：
- [x claude skill - AI 代理专业技能管理](/mod/claude.md)
