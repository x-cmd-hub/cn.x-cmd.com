---
url: /mod/openclaw/cookbook-5.md
---

# 配置 Telegram 机器人

::: danger ⚠️ 安全提示
OpenClaw 是一个强大的 AI Agent（智能体）平台，具备执行复杂任务的能力。<br>为防止智能体失控或持续运行，X-CMD 提供了"最后手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

该工具可作为"紧急制动"手段，可执行以下操作：
- 强制熔断：立即终止所有相关的智能体进程；
- 数据保全：归档智能体的记忆数据；
- 彻底清理：清除原始运行目录，根除其自动恢复运行的风险。

相关阅读：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 发布 0.7.15，一句命令杀死所有运行的 Agent](https://x-cmd.com/blog/260201)
:::


本期教程将从零搭建 openclaw 环境，并绑定 Telegram bot 作为聊天入口。

## (第一步) 创建 Telegram 机器人

1. 添加 [BotFather](https://t.me/botfather) channel

2. 发送 /newbot 指令，按提示设置机器人名称和用户名（必须以bot结尾）。
- 创建成功后，BotFather 会提供一串API Token，复制并保存好。

![BotFather](/image/mod/openclaw.5_1.webp)

## (第二步) 安装 openclaw 并配置

```bash
x openclaw --install
```

进入 openclaw 的交互初始化配置

```bash
x openclaw onboard
```

仅设置使用的 AI 模型

![初始化配置](/image/mod/openclaw.6_4.webp)

在选择聊天 channel "Telegram" 并输入 telegram bot token。

![选择聊天 Telegram channel](/image/mod/openclaw.5_2.webp)

其余配置按照需要进行添加

完成初始化配置后，进入网页 Chat 界面，发送消息测试 AI 模型是否正常工作

![初始化配置完成,进入 Web UI](/image/mod/openclaw.6_6.webp)

PS: 如果没出现上图的选择 UI，说明服务启动失败，可执行下面的命令，手动启动服务并显示日志

```bash
# 如果没有正常启动运行下列命令
x openclaw gateway --port 18789 --verbose # 关闭终端服务也将停止

# 在后台启动服务
x openclaw gateway --port 18789 --verbose & # 关闭终端服务继续运行
```

在终端或网页发送消息，测试设置的 AI 模型是否正常工作

![发送消息测试 AI 模型是否正常工作](/image/mod/openclaw.6_7.webp)

## Telegram bot 与 openclaw 进行配对

- 默认情况下 OpenClaw bot 是非公开机器人。需要进行消息配对之后才能正常使用。
1. 在 telegram bot 聊天中发送 /start，bot 会返回匹配码，根据提示运行以下命令。
```bash
openclaw pairing approve telegram <code>
```
![telegram 匹配码](/image/mod/openclaw.5_3.webp)

![openclaw 配对结果](/image/mod/openclaw.5_4.webp)

2. 到此全部流程都已经完成了，可以开始愉快的跟 AI bot 进行沟通了。

![开始聊天](/image/mod/openclaw.5_5.webp)


最后给大家介绍常用的几个命令

```bash
openclaw gateway                 # 启动服务
openclaw gateway stop            # 关闭服务
openclaw gateway restart         # 重启服务
```
