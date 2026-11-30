---
url: /mod/weixin/cookbook-2.md
---

# 微信接入 AI Agent

`x weixin` 提供微信机器人接入能力。登录后启动机器人服务，再通过 `x claw` 即可在微信中与 AI Agent 交互。

## 登录微信机器人

首先登录微信机器人账号：

```bash
x weixin login
```

![x weixin login](/image/mod/weixin_login.webp)

登录成功后，凭证会自动保存到本地，后续使用无需重复登录。

## 启动服务

运行以下命令启动微信机器人服务：

```bash
x weixin bot service start
```

服务在后台运行。

## 启动 Claw

接下来启动 Claw 服务：

```bash
x claw start
```

## 开始使用

在微信中向 **微信ClawBot** 发送消息，`x claw` 自动接收并调用 Claude Code 处理后回复。

![run](/image/mod/claw.1_3.webp)
