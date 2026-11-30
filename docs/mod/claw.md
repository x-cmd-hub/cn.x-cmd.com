---
url: /mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

把你的 AI（Claude、Kimi、Codex 等）接入微信、企业微信、飞书、Telegram。

在群里 @机器人即可对话，AI 会自主查资料、写代码、处理数据，并把结果发回群里。

直接输入 x claw 即可和 AI 管理员对话，管理所有平台、查看聊天记录、设置定时任务。


::: tip 直接输入 x claw，和 AI 管理员对话，管理所有 IM 平台、查看聊天记录、设置定时任务。
x claw start 启动后台服务，然后通过 x claw connect &lt;im&gt; 连接具体平台。

x claw 'msg' 单条处理，不用进交互模式也能快速查询或执行一次性任务。
:::


## 例子

示例: 直接和 AI 管理者对话

```sh
x claw
```

示例: 启动 claw 后台服务

```sh
x claw start
```

示例: 启动服务后连接微信

```sh
x claw connect weixin
```

示例: 单条查询聊天记录，快速获取摘要

```sh
x claw '今天飞书群有什么重要消息'
```

示例: 一句话总结讨论并提取 action items

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

示例: 启动服务并连接飞书所有群聊

```sh
x claw start && x claw connect feishu:groups
```

示例: 查看服务、IM 连接和定时任务状态

```sh
x claw status
```

示例: 查看 claw 服务实时日志

```sh
x claw log
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claw start](/mod/claw/start.md) | 启动 x claw 后台服务 |
| [x claw stop](/mod/claw/stop.md) | 停止 x claw 后台服务，机器人停止接收和回复消息 |
| [x claw restart](/mod/claw/restart.md) | 重启 x claw 后台服务，重新连接 IM 平台 |
| [x claw service](/mod/claw/service.md) | 管理 x claw 后台服务 |
| [x claw status](/mod/claw/status.md) | 查看网关服务状态 |
| [x claw log](/mod/claw/log.md) | 查看网关服务日志（按时间线排序） |
| [x claw connect](/mod/claw/connect.md) | 连接指定 IM 平台及会话，激活消息监听通道。支持同时连接多个平台。 |
| [x claw disconnect](/mod/claw/disconnect.md) | 断开指定 IM 平台及会话的连接，停止对应的消息监听。支持同时断开多个平台。 |
| [x claw agentrequest](/mod/claw/agentrequest.md) | 向 AI Agent 发送消息请求，触发 Agent 执行指定任务并将结果回复到对应 IM 会话。 |
| [x claw weixin](/mod/claw/weixin.md) | 微信消息查询工具 |
| [x claw telegram](/mod/claw/telegram.md) | Telegram 消息查询工具 |
| [x claw feishu](/mod/claw/feishu.md) | 飞书消息查询工具 |
| [x claw cron](/mod/claw/cron.md) | 定时任务管理（封装 x cron） |
| [x claw harness](/mod/claw/harness.md) | 查看或切换 claw 使用的默认 agent harness（如 claude、codex、kimi-cli 等）。 |
| [x claw manager](/mod/claw/manager.md) | x claw 的默认子命令。与 claw 核心管理者对话，管理 IM 平台、聊天记录和定时任务。 |
| [x claw workspace](/mod/claw/workspace.md) | 手动检查并更新 workspace 模板 |
| [x claw init](/mod/claw/init.md) | 初始化 claw 所需的 AI Agent 配置（内部执行 x agent init） |
| [x claw qywx](/mod/claw/qywx.md) | 企业微信消息查询工具 |
