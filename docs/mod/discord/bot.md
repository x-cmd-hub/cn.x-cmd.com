---
url: /mod/discord/bot.md
---
# x discord bot

发送消息

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x discord bot send](#x-discord-bot-send) | 发送消息 |


### x discord bot send

发送消息


- **例子**:

发送文本类型的消息到你的 discord

```sh
x discord bot send <content>
```

上传本地文件到你的 discord

```sh
x discord bot send file <file_path>
```

- **使用**:

```sh
x discord bot send [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--raw` |  |
| `--text` | 发送文本类型的消息 |
| `--file` | 上传本地文件 |
| `--card` | 发送卡片类型的消息 |
