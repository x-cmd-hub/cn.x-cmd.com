---
url: /mod/qywx/listen.md
---
# x qywx listen

监听企业微信消息（WebSocket 长连接）

## 例子

启动监听（输出到 stdout）

```sh
x qywx listen
```

以 JSON 格式输出消息

```sh
x qywx listen --json
```

启动监听并保存消息到文件

```sh
x qywx listen --fp
```

## 使用

```sh
x qywx listen [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--fp` | 将接收到的消息保存到数据文件 |
| `--json` | 以 JSON 格式输出 |
