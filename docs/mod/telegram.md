---
url: /mod/telegram.md
---
# x telegram

使用 x telegram 向你的 Telegram 群或频道发送消息。首次使用需要配置群机器人的 token。


::: tip 群机器人（x telegram bot）
用于向群聊或频道发送单向通知，例如 CI/CD 构建通知、服务器监控告警

首次使用需要配置 bot token

配置命令：x telegram --cfg token=&lt;token&gt;

Token 获取指引: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip 接入 x claw 作为私人 AI 助手：
1. 配置 bot token
2. 启动 Telegram 网关服务：x telegram bot service start
3. 启动 x claw 接入 Telegram: x claw start --telegram
:::


## 例子

交互模式初始化配置

```sh
x telegram init
```

设置群机器人的 token

```sh
x telegram --cfg token=<token>
```

发送文本消息到 Telegram 群

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

发送文本消息到 Telegram 频道

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

发送 a.png 图片到 Telegram 群

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

启动 Telegram 网关服务

```sh
x telegram bot service start
```

查看网关服务状态

```sh
x telegram bot service status
```

查看网关服务日志

```sh
x telegram bot service log
```

停止网关服务

```sh
x telegram bot service stop
```

## 使用

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--cfg` |  | telegram 配置管理 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--cur` | 当前会话默认值管理 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x telegram send](/mod/telegram/send.md) | 使用 Telegram 群机器人发送消息（等同于 x telegram bot send） |
| [x telegram bot](/mod/telegram/bot.md) | 使用 Telegram 群机器人发送消息 |
| [x telegram listen](/mod/telegram/listen.md) | 长轮询监听 Telegram 消息 |
| [x telegram parse](/mod/telegram/parse.md) | 解析 Telegram 消息数据，自动下载媒体文件 |
| [x telegram init](/mod/telegram/init.md) | 使用交互模式初始化配置 |
| [x telegram react](/mod/telegram/react.md) | 监听 Telegram 消息，根据指定模式自动回复消息 |
