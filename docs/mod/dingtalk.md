---
url: /mod/dingtalk.md
---
# x dingtalk

使用 x dingtalk 向你的钉钉群发送消息。首次使用需要配置 webhook url。


::: tip 钉钉群机器人 webhook url 获取指引: https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- 交互环境中可使用 `x dingtalk init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x dingtalk --cfg webhook=<webhook_url>` 添加 webhook url
:::


## 例子

设置 webhook url

```sh
x dingtalk --cfg webhook=<webhook>
```

发送文本消息到钉钉群

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

发送 markdown 消息到钉钉群

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

发送一个标题为 "Demo of Dingtalk"，链接到 "https://x-cmd.com/mod/dingtalk" 的富文本消息

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## 使用

```sh
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--cfg` |  | 钉钉配置管理 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--cur` | 当前会话默认值管理 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x dingtalk send](/mod/dingtalk/send.md) | 使用钉钉群机器人发送消息（等同于 x dingtalk bot send） |
| [x dingtalk bot](/mod/dingtalk/bot.md) | 使用钉钉群机器人发送消息 |
| [x dingtalk init](/mod/dingtalk/init.md) | 使用交互模式初始化配置 |
