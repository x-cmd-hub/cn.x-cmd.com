---
url: /mod/codex/cookbook-1.md
---

# `x codex` - 零门槛使用 Codex，一条命令即可接入 DeepSeek/Kimi/Zhipu，让终端秒变智能编程助理！

本指南将帮助你在几分钟内了解 x codex 的常用功能，并快速上手使用 OpenAI Codex，体验智能 AI 编程代理的强大功能。

## 一、零门槛！自动安装并启动 OpenAI Codex

::: tip
你无需手动安装 Codex
:::

**你无需手动安装 Codex**。当你运行 x codex 命令时，x-cmd 会自动检测当前环境是否已经安装 Codex。
如果尚未安装，x-cmd 将自动为你下载安装并完成配置，全程无需手动操作，无需手动部署 Node.js 或处理依赖安装。

## 二、模型自由切换！接入 ChatGPT、DeepSeek、Kimi、Zhipu 等 AI 模型

### 接入 ChatGPT 模型

Codex 默认使用 ChatGPT 系列的模型（如 gpt-5-codex、gpt-5 等）。要使用这些模型，你需要通过登录 ChatGPT 账号或配置 API Key。

登录方式：首次运行 x codex 时，系统会自动提示你登录。你可以选择以下任一方式：

::::ul
:::li ChatGPT 账户登录
适合 ChatGPT Plus 或 Team 订阅用户。直接使用你的 ChatGPT 账号登录即可，无需额外配置
:::

:::li API Key 接入
适合开发者和企业用户。按实际使用量计费，能提供更高的并发与调用配额
:::
::::

![1](/image/mod/codex.1_1.webp)

登录完成后，你的凭证将自动加密保存在本地。后续使用时无需重复登录，系统会自动读取已保存的凭证信息。

### 接入 DeepSeek/Kimi 等模型

::: warning 重要提醒
从 Codex v0.80.0+ 版本起，Codex 将 Responses API 作为唯一的推理接口，不再支持 chat/completions API。如果你的目标模型不支持 Responses API（如 DeepSeek），请使用以下方案：

1. **版本降级**：使用 `x env use codex=v0.80.0` 降级到旧版本
2. **替代方案**：使用 Claude Code 配合目标模型

相关讨论：
- [x-cmd/issues/363](https://github.com/x-cmd/x-cmd/issues/363)
- [openai/codex/discussions/7782](https://github.com/openai/codex/discussions/7782)
:::

除了 ChatGPT 系列模型，x codex 还支持接入其他 AI 模型作为 Codex 的后端驱动。

例如，你可以轻松将 Codex 切换为使用 DeepSeek 模型：
```bash
x deepseek init
x codex ds
```

![2](/image/mod/codex.1_2.webp)

执行以上命令后，Codex 将自动使用 DeepSeek 模型进行对话与编程辅助。同理，你也可以根据需要接入 Kimi、Zhipu 等模型。

::: info
更多、更详细的模型接入方法请参考相应的文档
:::

更多、更详细的模型接入方法请参考相应的文档：
- [接入 DeepSeek 模型](/mod/codex/cookbook-2.md)

## 三、扩展 AI 技能！用 x-cmd 管理 Codex Agent Skills

Codex 已正式支持 Agent Skills 机制，能让你的 Codex 可以通过扩展 Skill 更好的处理特定复杂任务，比如遵循品牌规范撰写技术文档、执行高级数据分析、或依据最佳实践审阅代码。你可以通过 `x codex` 模块的 `skill` 命令来统一管理这些 Skill，以下是常见的用法示例：

1. 查询可用的专业技能（Skills）：你可以使用 `x codex skill ll` 命令，查询 **x-cmd 平台与社区**共享的 Agent Skills 列表。
2. 为 Claude Code 添加专业技能：确定需要的技能后，使用 `x codex skill use` 命令可从远程仓库或本地路径快速安装。

关于 `x codex skill` 的更多内容，请参阅以下文章：
- [x codex skill - AI 代理专业技能管理](/mod/codex.md)
