---
url: /mod/qywx.md
---
# x qywx

使用 x qywx 发送、监听企业微信消息。


::: tip 群机器人（x qywx bot）
可用于向群聊发送单向通知，例如，CI/CD 构建通知（GitHub Actions），服务器监控告警

获取方式: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip 智能机器人（x qywx abot）
用于发送和接收消息，通过 WebSocket 启动后台监听消息服务

首次使用需要配置 bot_id 和 bot_secret（从企业微信开放平台创建应用获取）

配置命令：x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip 接入 x claw 作为私人 AI 助手：
1. 配置 bot_id 和 bot_secret
2. 启动企业微信后台监听消息服务：x qywx abot service start
3. 启动 x claw 接入企业微信: x claw start --qywx
:::


## 例子

交互模式初始化配置

```sh
x qywx init
```

发送文本消息到企业微信群

```sh
x qywx send --text "x-cmd 新版本发布成功"
```

使用智能机器人发送文本消息

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

启动智能机器人监听服务

```sh
x qywx abot service start
```

停止监听服务

```sh
x qywx abot service stop
```

启动交互式指令模式，将收到的消息作为命令执行并返回结果

```sh
x qywx react --runner repl
```

## 使用

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--cfg` |  | 企业微信配置管理 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--cur` | 当前会话默认值管理 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x qywx send](/mod/qywx/send.md) | 使用企业微信群机器人发送消息（等同于 x qywx bot send） |
| [x qywx bot](/mod/qywx/bot.md) | 使用企业微信群机器人发送消息 |
| [x qywx abot](/mod/qywx/abot.md) | 使用企业微信智能机器人发送消息和管理监听服务 |
| [x qywx react](/mod/qywx/react.md) | 监听企业微信消息，根据指定模式自动回复消息 |
| [x qywx listen](/mod/qywx/listen.md) | 监听企业微信消息（WebSocket 长连接） |
| [x qywx init](/mod/qywx/init.md) | 使用交互模式初始化配置 |
