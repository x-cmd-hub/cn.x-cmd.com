---
url: /mod/discord.md
---
# x discord

使用 x discord 向你的 Discord 群发送消息。首次使用需要配置 webhook url。


::: tip Discord 群机器人 webhook url 获取指引: https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- 交互环境中可使用 `x discord init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x discord --cfg webhook=<webhook_url>` 添加 webhook url
:::


## 例子

发送文本类型的消息到你的 discord

```sh
x discord send <content>
```

## 使用

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--cfg` |  | Discord 配置管理 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--cur` | 当前会话默认值管理 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x discord send](/mod/discord/send.md) | 发送消息 |
| [x discord bot](/mod/discord/bot.md) | 发送消息 |
| [x discord init](/mod/discord/init.md) | 使用交互模式初始化配置 |
