---
url: /mod/openclaw/cookbook-8.md
---

# 配置企业微信机器人

::: danger ⚠️ 安全提示
OpenClaw 是一个强大的 AI Agent（智能体）平台，具备执行复杂任务的能力。<br>为防止智能体失控或持续运行，X-CMD 提供了"最后手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

该工具可作为"紧急制动"手段，可执行以下操作：
- 强制熔断：立即终止所有相关的智能体进程；
- 数据保全：归档智能体的记忆数据；
- 彻底清理：清除原始运行目录，根除其自动恢复运行的风险。

相关阅读：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 发布 0.7.15，一句命令杀死所有运行的 Agent](https://x-cmd.com/blog/260201)
:::

本期教程将从零搭建 OpenClaw 环境，搭配 `@wecom/wecom-openclaw-plugin` 插件用于连接企业微信和 OpenClaw，达到在企业微信上直接指挥 OpenClaw 的目的。

::: info 长连接模式 - 无需服务器
企业微信支持 **WebSocket 长连接模式**，无需公网服务器、无需端口映射或反向代理。可以在本地电脑、内网环境、NAS 上运行。
:::

## (第一步) 创建企业微信智能机器人

1. 在企业微信客户端中，点击「工作台」-「智能机器人」，然后「创建机器人」-「手动创建」，选择 API 模式创建

![创建机器人](/image/mod/openclaw.8_1.webp)
![选择 API 模式创建](/image/mod/openclaw.8_2.webp)

2. 选择以「长连接」方式创建，获取 **Bot ID** 和 **Secret**，记录备用

![选择长连接并获取凭证](/image/mod/openclaw.8_3.webp)

## (第二步) 安装 OpenClaw 并配置

大部分人已经安装并配置好了 OpenClaw，这里不做介绍，如果你还不会安装、配置，可以点击下方链接查看：

- [初始化配置](/mod/openclaw/cookbook-2.md)

## (第三步) 添加企业微信 channel

将获取的 Bot ID 和 Secret 进行配置

```bash
x qywx init
```

![配置机器人](/image/mod/openclaw.8_4.webp)


连接企业微信

```bash
x openclaw --setup qywx
```

![连接企业微信](/image/mod/openclaw.8_5.webp)


发一条消息给你的机器人，就会收到一个配置密钥，然后通过以下命令配对机器人：

```bash
x openclaw pairing approve wecom <pairing code>
```

![配对成功确认](/image/mod/openclaw.8_6.webp)

配对成功后，就可以跟你的龙虾聊天了

![与龙虾对话](/image/mod/openclaw.8_7.webp)
