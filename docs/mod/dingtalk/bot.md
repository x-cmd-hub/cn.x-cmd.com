---
url: /mod/dingtalk/bot.md
---
# x dingtalk bot

使用钉钉群机器人发送消息

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | 使用钉钉群机器人发送消息 |


### x dingtalk bot send

使用钉钉群机器人发送消息


- **例子**:

发送文本消息到钉钉群

```sh
x dingtalk bot send --text "x-cmd 新版本发布成功"
```

发送 markdown 消息到钉钉群

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

发送一个标题为 "Demo of Dingtalk"，链接到 "https://x-cmd.com/mod/dingtalk" 的富文本消息

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **使用**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--raw` |  | 发送原始的 JSON 数据 |
| `--text` |  | 发送文本消息 |
| `--markdown` |  | 发送 markdown 消息 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--link` | 发送链接消息 |
| `--richtext` | 发送富文本消息 |
| `--sing_action` | 发送整体跳转 ActionCard 消息 |
| `--multi_action` | 发送独立跳转 ActionCard 消息 |
