---
url: /mod/claw/cookbook-4.md
---

# 企业微信接入 AI Agent

`x qywx` 提供企业微信机器人接入能力。搭配 `x claw` 使用，登录后启动机器人服务，即可在企业微信中与 AI Agent 交互。

## 创建企业微信智能机器人

1. 在企业微信客户端中，点击「工作台」-「智能机器人」，然后「创建机器人」-「手动创建」，选择 API 模式创建

![创建机器人](/image/mod/openclaw.8_1.webp)
![选择 API 模式创建](/image/mod/openclaw.8_2.webp)

2. 选择以「长连接」方式创建，获取 **Bot ID** 和 **Secret**，记录备用

![选择长连接并获取凭证](/image/mod/openclaw.8_3.webp)

## 初始化配置

配置 webhook：

```bash
x qywx init
```

## 启动 Claw

接下来启动 Claw 服务：

```bash
x claw start
```

## 开始使用

在企业微信中向机器人发送消息，`x claw` 自动接收并调用 Claude Code 处理后回复。

