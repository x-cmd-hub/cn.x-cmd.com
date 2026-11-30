---
url: /mod/claude/cookbook-6.md
---

# Claude Code 接入 OpenRouter 多模型网关教程 - x claude openrouter 配置指南

[OpenRouter](https://openrouter.ai) 是一个统一的 LLM API 网关，把 Anthropic、OpenAI、Google、Meta、DeepSeek 等厂商的数百个模型聚合在同一个 OpenAI 兼容接口下。本教程将带你用 `x claude openrouter` 完成整个接入流程。

## 🚀 快速上手

整个流程只需三步：获取 Key → 初始化配置 → 启动 Claude Code。

::::ol
:::li 获取 OpenRouter API Key
前往 [openrouter.ai/keys](https://openrouter.ai/keys) 注册账号并创建一个新的 API Key。建议为 Claude Code 单独创建一个 Key，便于后续按用途管理用量与额度。
:::

:::li 配置 OpenRouter
一行命令进入交互式初始化：
```bash
x openrouter init
```
系统会提示你粘贴刚才获取的 API Key，并可顺便设置默认主模型与子代理模型。配置完成后，x-cmd 会把 Key、端点与默认模型安全地写入环境变量，供 `x claude openrouter` 与其他 OpenRouter 相关模块读取。

![1](/image/mod/claude.4_1.webp)
:::

:::li 启动 Claude Code
完成初始化后，在终端运行：
```bash
x claude openrouter
```
x-cmd 会自动把以下环境变量注入到 Claude Code 进程：

- `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` —— 把请求路由到 OpenRouter 网关
- `ANTHROPIC_AUTH_TOKEN=<你的 OpenRouter Key>` —— 替换官方鉴权
- `ANTHROPIC_MODEL` —— 启动时使用的默认主模型
- `ANTHROPIC_SMALL_FAST_MODEL` —— 子代理使用的轻量模型

启动后即可像往常一样与 Claude Code 对话：文件读写、代码搜索、终端命令、Agent Skills 等能力都不会因为切换后端而受到影响。
:::
::::

## 🧠 在 Claude Code 中切换模型

OpenRouter 网关的价值在于"一个端点，多个模型"。接入完成后，你可以在不重启 Claude Code 的情况下切换底层模型：

- **启动前指定**：在 `x openrouter init` 交互式过程中选择主模型与子代理模型，例如 `anthropic/claude-sonnet-4.5`、`openai/gpt-5.4`、`google/gemini-2.5-pro`、`deepseek/deepseek-chat` 等。
- **运行中切换**：在 Claude Code 对话框中使用 `/model` 命令选择当前会话使用的模型，切换即时生效。
- **按需对比**：在同一个项目里针对不同子任务使用不同模型（例如架构设计用 Claude、补全与轻量任务用更便宜的 Flash 模型）。

完整可选模型列表可在 [openrouter.ai/models](https://openrouter.ai/models) 浏览，并按价格、上下文长度、是否支持工具调用等维度筛选。

## ❓ 常见问题 (FAQ)

### 💸 Q1：使用 OpenRouter 的成本如何？

OpenRouter 采用透明的按 Token 计费模式，通常比直接调用官方 API 更具性价比。你可以在 OpenRouter 控制台实时查看使用情况和费用。

### 🛠️ Q2：Claude Code 的原有功能会受影响吗？

不会。`x claude openrouter` 只是更换了推理引擎，Claude Code 的文件操作、代码搜索、终端执行等核心能力完全保留。

### 🚀 Q3：哪个模型最适合我？

这取决于你的具体需求：
- 追求最新技术栈支持 → **GPT-5**
- 重视代码质量和架构 → **Claude 4.5 Sonnet**
- 需要多语言支持 → **Gemini Pro**
- 偏好开源生态 → **Llama 3**

建议在实际项目中尝试不同模型，找到最适合你工作风格的 AI 伙伴。
