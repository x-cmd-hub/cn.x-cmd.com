---
url: /mod/openclaw/cookbook-2.md
---

# 配置 1，先从连接大模型开始，并用管理页面先用为快

::: danger ⚠️ 安全提示
OpenClaw 是一个强大的 AI Agent（智能体）平台，具备执行复杂任务的能力。<br>为防止智能体失控或持续运行，X-CMD 提供了"最后手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

该工具可作为"紧急制动"手段，可执行以下操作：
- 强制熔断：立即终止所有相关的智能体进程；
- 数据保全：归档智能体的记忆数据；
- 彻底清理：清除原始运行目录，根除其自动恢复运行的风险。

相关阅读：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 发布 0.7.15，一句命令杀死所有运行的 Agent](https://x-cmd.com/blog/260201)
:::


配置并不难，只是需要一些耐心 ～ 为了让整个过程更系统，更容易理解，我们把配置分成 2 个主要板块：

1. 为了连通 AI 大脑，需要配置访问大语言模型的认证
2. 为了能够从社交软件接通信息，需要配置社交软件的登陆认证

我们的教程先帮助你完成 1，因为完成 1 后，就可以在终端或者网页端快速发信息测试，完成第一个里程碑，然后再打通社交软件。

注意，其实相对更复杂的第二步并非必须 -- 如果你拥有服务器，并直接使用管理页面发信息。
<!--

## 配置 openai, claude, gemini API KEY

```bash
x openclaw setup --openai <key>
x openclaw setup --gemini <key>
x openclaw setup --glm <key>
x openclaw setup --kimi <key>
``` -->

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

### 3. 跳过社交软件配置（可选）

向导会询问是否配置社交软件。为了快速跑通流程，这一步我们可以先**跳过**，优先打通网页端。

![社交软件配置](/image/mod/openclaw.6_5.webp)

### 4. 配置 Skills 与 Hooks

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

现在，你的第一个里程碑已经达成！ 打开浏览器访问：http://127.0.0.1:18789/chat, 你就可以在网页里开始与你的 AI 助手工作了。

## 用 SSL 保护你的服务器

如果你是在独立服务器，并拥有域名，可以用 certbot 签名 SSL 来保护你的服务器。

```bash
# 安装 certbot
x env use certbot
certbot
```
