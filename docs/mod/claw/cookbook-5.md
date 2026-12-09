---
url: /mod/claw/cookbook-5.md
---

# Telegram 接入 AI Agent

`x telegram` 提供 Telegram 机器人的接入能力。搭配 `x claw`，你可以直接在 Telegram 中与 AI Agent 交互。

## 创建 Telegram 机器人

1. 添加 [BotFather](https://t.me/botfather) channel

2. 发送 /newbot 指令，按提示设置机器人名称和用户名（必须以 "bot" 结尾）。
- 创建成功后，BotFather 会提供一串 API Token，复制并保存好。

![BotFather](/image/mod/openclaw.5_1.webp)

## 初始配置

配置 token：

```bash
x telegram init
```

## 启动服务

```bash
x telegram bot service start
```

服务在后台运行。

## 启动 Claw

```bash
x claw start
```

## 开始使用

在 Telegram 中向机器人发送消息。`x claw` 自动接收、处理，并通过 Claude Code 回复。
