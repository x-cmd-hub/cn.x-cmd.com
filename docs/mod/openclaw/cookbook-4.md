---
url: /mod/openclaw/cookbook-4.md
---

# 🚀 快速上手：在 WhatsApp 上使用 OpenClaw

::: danger ⚠️ 安全提示
OpenClaw 是一个强大的 AI Agent（智能体）平台，具备执行复杂任务的能力。<br>为防止智能体失控或持续运行，X-CMD 提供了"最后手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

该工具可作为"紧急制动"手段，可执行以下操作：
- 强制熔断：立即终止所有相关的智能体进程；
- 数据保全：归档智能体的记忆数据；
- 彻底清理：清除原始运行目录，根除其自动恢复运行的风险。

相关阅读：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 发布 0.7.15，一句命令杀死所有运行的 Agent](https://x-cmd.com/blog/260201)
:::


想在 WhatsApp 上拥有一个随时待命的 AI 助手吗？无论是帮你写代码、翻译文档，还是单纯的闲聊，**OpenClaw**（原名 Clawdbot）能通过 WhatsApp Web 协议将大模型能力无缝接入你的手机。

本教程将带你跳过繁琐的理论，直接进入实战。

## 🛠️ 第一步：安装 OpenClaw

为了更好使用 OpenClaw，我们打造了 openclaw 模块。用户可以一键安装使用:

```bash
x openclaw --install
```

注意，这个命令除了安装 openclaw 之外，还会安装运行 openclaw 所需要的常用命令工具，如收发工具，等等。另外，如果你在 macOS，还会调用 brew 安装 macOS 平台特有的工具。

> 如果你没有 brew，可以运行 `x i brew` 来快速安装 brew

---

## 采用官方的向导来配置

```bash
x openclaw onboard
```

### 1. 选择配置模式

启动后，阅读并同意条款，你将看到两个选项：

* **Quickstart（快速启动）**：推荐选项。自动引导完成核心配置，后续可通过 `x openclaw configure` 修改。
* **Manual（手动配置）**：适合高级用户自定义细项。

这里我们选择 **Quickstart**。

### 2. 挑选你的 AI 模型

根据你的 API 账号情况，选择对应的供应商（OpenAI, Gemini, Claude, Kimi 等）和具体的模型型号。

![配置模型](/image/mod/openclaw.2_1.webp)

### 3. 连接 WhatsApp (扫码登录)

在这一步选择 WhatsApp 后，终端会显示一个二维码。打开手机 WhatsApp -> **设置** -> **已连接的设备** -> **关联设备**，扫描终端里的二维码。
扫描成功后，终端会提示 `WhatsApp logged in`。

![配置模型](/image/mod/openclaw.5_2.webp)

### 4. 配置技能（Skills）与钩子（Hooks）

在向导过程中，系统会询问是否配置预设的“技能”。

* **技能安装**：可以直接确认安装。向导通常会询问你使用哪种包管理器，如果你已安装 Node.js，选择 **npm** 即可。
* **挑选功能**：你可以根据描述挑选喜欢的技能，或者直接跳过（后续在对话中也能随时安装）。

![配置 Skills](/image/mod/openclaw.2_2.webp)

向导最后会询问是否开启以下三个重要插件，建议全部开启：

* **`boot-md`（启动引导）**：在每次机器人启动时自动加载一段 Markdown 文本。你可以把自定义规则、偏好设置或项目背景写在这里。
* **`command-logger`（命令日志）**：记录你在终端执行的关键操作。这对于后续排查问题和复盘非常有用。
* **`session-memory`（会话记忆）**：保存聊天状态，让机器人在下次启动后依然能“记得”之前的上下文。

## 启动 gateway

配置完成后，执行以下命令启动服务：

```bash
x openclaw gateway
```

![启动 gateway](/image/mod/openclaw.2_3.webp)

如果你的系统是 linux，且没有安装 systemd，你可以执行以下命令启动服务：

```bash
x openclaw start
```

启动后就可以在 WhatsApp 上跟你的 AI 助理聊天了。

![测试连接](/image/mod/openclaw.4_1.webp)

---

## ❓ 常见问题 (FAQ)

| 问题 | 解决方法 |
| --- | --- |
| **二维码显示乱码？** | 尝试放大终端窗口，或更换支持 UTF-8 的终端（如 iTerm2, VS Code Terminal）。 |
| **经常断开连接？** | 确保运行 OpenClaw 的设备没有进入睡眠模式，且网络稳定。 |
| **机器人不回复？** | 检查 `openclaw gateway` 的日志。如果是群聊，默认需要 **@机器人** 才会触发回复。 |
