---
url: /mod/claw/cookbook-2.md
---

# 飞书接入 AI Agent

在给飞书接入 AI 时，很多开发者会遇到一个问题：使用现成的方案（比如 openclaw）往往需要绑定它们自带的 Agent 引擎来处理消息。
但如果你的工作流已经重度依赖 Claude Code、Cursor 或 Codex 等本地引擎，这种强制绑定反而成了限制。

**`x-cmd`** 的 `x claw` + `x feishu` 这套组合正好对症下药：飞书消息怎么接、交给 Claude / Codex / Kimi / Gemini 中哪个 AI 引擎处理 —— **全由你说了算**。

## 接入飞书单聊

以下步骤将 AI Agent 接入飞书单聊，让 Agent 成为你的私人 AI 助手 —— 在飞书中直接与它私聊对话，随时差遣它帮你干活。

### 第一步：登录飞书并配置机器人

运行以下命令，扫描二维码登录飞书：

```bash
x feishu login
```

<img src="/image/mod/claw.2_1.webp" alt="feishu login" style="max-width: 400px; width: 100%;" />

用飞书 App 扫码后会提示你选择：

- 选择已有机器人：如果你之前创建过飞书机器人，可以直接选择使用
- 创建新机器人：首次使用选择此项，自动创建一个飞书机器人

登录成功后，自动保存机器人凭证（app_id 和 app_secret），并给你发送一条消息，以此来获得单聊的 chat id（启动单聊监听服务需要此 id）

### 第二步：配置 AI Agent

运行交互式配置命令，选择你要使用的 Agent 工具：

```bash
x agent init
```

- 已有配置： 如果你此前已配置过 Claude Code 或 Codex，直接在列表中选择即可。
- 首次配置： 如果是首次使用，以“Claude Code + Minimax”为例，只需在 x-cmd 启动的 TUI 界面中选择 claude-minimax，输入你的 API Key 并回车，即可快速配置。

### 第三步：连接飞书

完成上述配置后，通过以下命令启动 `claw` 服务，将飞书消息流与你选定的 AI Agent 桥接：

```bash
x claw start --feishu
```

连接成功后，你就可以直接在飞书私聊窗口中与它对话，让它成为处理你日常任务的私人助手。

## 常见问题

### Q: 为什么有时候 AI 回复消息很慢？

这是因为 x feishu 引入了自适应轮询（Adaptive Polling）机制。为了防止频繁请求导致飞书 API 调用限制，并优化资源消耗，x feishu 会根据每个群的最近消息活跃度，动态调整拉取消息的间隔时间：

| 群活跃度 | 时间条件 | 轮询间隔 |
|----------|----------|----------|
| 活跃 | 1 分钟内有消息 | 2 秒 |
| 一般 | 5 分钟内有消息 | 10 秒 |
| 冷群 | 5 分钟以上没消息 | 30 秒 |
