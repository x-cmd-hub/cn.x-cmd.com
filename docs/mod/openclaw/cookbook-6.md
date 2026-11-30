---
url: /mod/openclaw/cookbook-6.md
---

# 配置飞书机器人

::: danger ⚠️ 安全提示
OpenClaw（原名 Clawdbot ）与智能体相关功能可能存在一定风险。<br>为防止智能体失控或持续运行，X-CMD 提供了“最后手段”工具 [`x gram`](https://x-cmd.com/mod/gram)。

该工具可作为“紧急制动”手段，可执行以下操作：
- 强制熔断：立即终止所有相关的智能体进程；
- 数据保全：归档智能体的记忆数据；
- 彻底清理：清除原始运行目录，根除其自动恢复运行的风险。

相关阅读：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 发布 0.7.15，一句命令杀死所有运行的 Agent](https://x-cmd.com/blog/260201)
:::


本期教程将从零搭建 OpenClaw 环境，搭配 `@m1heng-clawd/feishu` 插件用于连接飞书和 OpenClaw，达到在飞书上直接指挥 OpenClaw 的目的。

## (第一步) 创建飞书机器人

1. 进入飞书开发者后台

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. 创建机器人应用并发布

![创建机器人应用](/image/mod/openclaw.6_1.webp)

3. 查看应用，获取 AppID 和 App Secret

![获取 AppID 和 App Secret](/image/mod/openclaw.6_2.webp)

4. 记录后续需要使用 AppID 和 App Secret

![记录 AppID 和 App Secret](/image/mod/openclaw.6_3.webp)

## (第二部) 安装 OpenClaw 并配置

```bash
x openclaw --install
```

进入 OpenClaw 的交互初始化配置

```bash
openclaw onboard
```

仅设置使用的 AI 模型

![初始化配置](/image/mod/openclaw.6_4.webp)

在选择聊天 channel "Skip for now" 进行跳过

![选择聊天 channel](/image/mod/openclaw.6_5.webp)

其余配置按照需要进行添加

完成初始化配置后，进入网页 Chat 界面，发送消息测试 AI 模型是否正常工作

![初始化配置完成,进入 Web UI](/image/mod/openclaw.6_6.webp)

PS: 如果没出现上图的选择 UI，说明服务启动失败，可执行下面的命令，手动启动服务查看日志

```bash
openclaw gateway --port 18789 --verbose
```

在终端或网页发送消息，测试设置的 AI 模型是否正常工作

![发送消息测试 AI 模型是否正常工作](/image/mod/openclaw.6_7.webp)

## (第三步) 安装 `@m1heng-clawd/feishu` 插件，添加飞书 channel

```bash
openclaw plugins install @m1heng-clawd/feishu
```

将获取的 AppID 和 App Secret 进行配置

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![配置飞书机器人参数](/image/mod/openclaw.6_8.webp)

完成后重启，生效

```bash
openclaw gateway restart
```

在飞书中找到机器人应用，开启聊天

![在飞书中找到机器人应用，开启聊天](/image/mod/openclaw.6_9.webp)

![开启聊天](/image/mod/openclaw.6_10.webp)


最后给大家介绍常用的几个命令

```bash
openclaw gateway                 # 启动服务
openclaw gateway stop            # 关闭服务
openclaw gateway restart         # 重启服务
```
