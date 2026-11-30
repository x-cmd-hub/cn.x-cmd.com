---
url: /mod/claw/cookbook-5.md
---

# Telegram 接入 AI Agent

`x telegram` 提供 Telegram 机器人接入能力。搭配 `x claw` 使用，登录后启动机器人服务，即可在 Telegram 中与 AI Agent 交互。

## 创建 Telegram 机器人

1. 添加 [BotFather](https://t.me/botfather) channel

2. 发送 /newbot 指令，按提示设置机器人名称和用户名（必须以bot结尾）。
- 创建成功后，BotFather 会提供一串API Token，复制并保存好。

![BotFather](/image/mod/openclaw.5_1.webp)

## 初始化配置

配置 token：

```bash
x telegram init
```

## 启动 Claw

接下来启动 Claw 服务：

```bash
x claw start
```

## 开始使用

在 Telegram 中向机器人发送消息，`x claw` 自动接收并调用 Claude Code 处理后回复。
