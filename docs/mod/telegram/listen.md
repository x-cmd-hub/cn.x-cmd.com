---
url: /mod/telegram/listen.md
---
# x telegram listen

长轮询监听 Telegram 消息

## 例子

启动长轮询监听 Telegram 消息

```sh
x telegram listen
```

启动监听并保存消息到数据文件

```sh
x telegram listen --fp
```

以 JSON 格式输出消息

```sh
x telegram listen --json
```

## 使用

```sh
x telegram listen [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--fp` | 将接收到的消息保存到数据文件 |
| `--json` | 以 JSON 格式输出消息 |
| `--timeout` | 超时时间（秒） |
| `--offset` | 起始 offset |
