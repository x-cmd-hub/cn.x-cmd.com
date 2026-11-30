---
url: /mod/claw/cookbook-1.md
---

# 把 Claude Code 装进你的微信，随时差遣 AI 帮你干活

相比 OpenClaw，`x claw` 有三个显著优势：

- **轻量高效**：用 bash 实现，体积小，无需额外依赖，服务器和容器环境都能快速部署
- **安全可靠**：不暴露任何网络端口，无需配置防火墙，从源头杜绝安全风险
- **无风险使用 Claude/Codex 官方订阅套餐**：能让你安全使用 Claude Code、Gemini CLI、Codex 等官方订阅套餐，不会导致封号

## 快速上手

### 第一步：接入微信

```bash
x weixin login
```

![weixin](/image/mod/claw.1_2.webp)

运行后弹出二维码，用微信扫码接入。

### 第二步：启动 Claw

```bash
x claw start
```

### 第三步：开始使用

在微信中发送消息给 Claude Code，`x claw` 自动接收、处理并回复。

![run](/image/mod/claw.1_3.webp)

## 常见问题（FAQ）

### Q: 如果服务意外中断怎么办？

`x claw` 内置自动重连机制，服务恢复后会继续接收遗漏的消息，不会丢失任何对话内容。

### Q: 如何查看 AI 的工作记录？

`x claw` 将每次对话和工作成果以 Markdown 格式保存在了本地工作区的 `memory/` 目录中，你可随时回溯查看历史记录。

### Q: 使用 Claude Code 等官方订阅套餐会不会被封号？

不会。`x claw` 通过调用本地已安装的 Claude Code、Gemini CLI、Codex 等官方命令来执行任务，属于这些官方工具的正常使用场景，不违反订阅协议。

### Q: 如何配置 Claude Code 使用其他模型？

如果你想让 Claude Code 使用 **DeepSeek V4** 等其他模型，请[参考相应接入文档](/mod/claude/cookbook-5.md)。

### Q: 如何切换 Codex、Kimi CLI 作为 Agent 引擎？

运行交互式配置命令：

```bash
x agent init
```

按照指引选择目标引擎，即可完成切换。
