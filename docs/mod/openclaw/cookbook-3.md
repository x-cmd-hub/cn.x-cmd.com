---
url: /mod/openclaw/cookbook-3.md
---

# 配置2：让你的 OpenClaw 打通社交软件 🦞

::: danger ⚠️ 安全提示
OpenClaw（以前叫 Clawdbot）以及相关的 agent 功能可能存在一定风险。<br>为防止 agent 失控或持续运行，X-CMD 提供了"最后手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

该工具可作为"紧急制动"手段，可执行以下操作：
- 强制终止：立即终止所有相关的 agent 进程；
- 数据保全：归档 agent 的记忆数据；
- 彻底清理：清除原始运行目录，根除其自动恢复运行的风险。

相关阅读：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 发布 0.7.15，一句命令杀死所有运行的 Agent](https://x-cmd.com/blog/260201)
:::

恭喜你，已经进入到最后一项配置。这项配置可能稍微需要一些耐性。

OpenClaw 的核心是一个 **Gateway（网关）**。无论你连接的是哪个软件，所有的信息最终都会汇聚到这个网关处理。

从上手容易角度，我们推荐你首选 WhatsApp 和 Telegram；如果你在中国大陆访问，那么推荐飞书（Lark）和企业微信。

## 1. 社交平台选择指南

从上手难度和功能丰富度来看，我们对热门渠道进行了横向对比：

| 社交软件 | 配置难度 | 独立服务器 | 备注 |
| --- | --- | --- | --- |
| **WhatsApp** | ⭐ (扫码即用) | 不需要 | 这是最简单的配置方式 -- 注意在中国大陆不可使用 |
| **Telegram** | ⭐⭐ (需要配置 bot) | 不需要 | 配置好这个 bot 后，后面还能与 x-cmd 和其它 agent 衍生很多玩法，强烈建议 -- 注意在中国大陆不可使用 |
| **Discord** | ⭐⭐⭐ (开发者模式) | 不需要 | 需要创建一个 Discord 应用程序，获取 Bot 令牌，并进行相应的配置 |
| **飞书 (Lark)** | ⭐⭐⭐ | 不需要 | 需要安装插件和后台配置。这是在中国大陆最好的配置方式，强烈建议 |
| **企业微信** | ⭐⭐⭐⭐ | **需要** | 需要后台配置，相对更复杂 |
| **iMessage** | ⭐⭐⭐ | 不需要 | 注意，你需要两个 iMessage 账号才能完成配置 |

![创建机器人应用](/image/mod/openclaw.5_2.webp)

我们针对使用比较多的 APP 做了以下教程：

- [接入 WhatsApp](/mod/openclaw/cookbook-4.md)
- [接入 Telegram](/mod/openclaw/cookbook-5.md)
- [接入飞书 (Lark)](/mod/openclaw/cookbook-6.md)

我们教程还在不断补充当中。你可以选择适合的方式。后续更新更多软件的接入方式。

## 2. 核心概念：你必须知道的"潜规则"

在开始配置前，请理解以下 OpenClaw 的设计逻辑：

### 🔒 安全配对 (Pairing)

为了防止你的机器人被陌生人骚扰，OpenClaw 默认开启了**配对模式**。

* **初次接触**：当你在新渠道（如 Telegram）第一次给机器人发信息时，它会返回一个配对码。
* **确认授权**：你需要在 OpenClaw 宿主机运行 `openclaw pairing approve <channel> <code>` 才能建立连接。

![安全配对](/image/mod/openclaw.5_4.webp)

### 🤖 独立对话 vs. 群聊隔离

* **私聊 (DMs)**：默认共享 Agent 的 `main` 会话。
* **群聊 (Groups)**：每个群组都有独立的会话 ID，防止上下文混淆。
* **提及响应**：在群聊中，OpenClaw 通常需要被 **@提及 (Mention)** 才会回复，避免刷屏。

## FAQ

### Q1: 是否只能选择一种社交软件

不是，你可配置多个社交软件。openclaw 把每种不同的社交软件连接称之为 channel。

### Q2: 为什么我的机器人不理我？

请按以下顺序排查：

1. **运行 `openclaw doctor`**：这是最好的自检工具，能发现大部分配置错误。
2. **检查 Intent**：如果是 Discord，检查 Message Content Intent 是否开启。
3. **检查配对**：查看终端是否正在等待你输入 `pairing approve`。

### Q3: 可以不配置社交软件就能使用吗 ？

可以，直接通过 openclaw 的后台发信息给机器人。但你需要配置好密码，如果在公网和不安全网络内，并最好配置 SSL。详情请查看配置1。
