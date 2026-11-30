---
url: /mod/discord/send.md
---
# x discord send

发送消息

## 例子

发送文本类型的消息到你的 discord

```sh
x discord send <content>
```

上传本地文件到你的 discord

```sh
x discord send file <file_path>
```

## 使用

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--text` |  | 发送文本类型的消息 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--file` | 发送本地文件 |
| `--card` | 发送卡片类型的消息 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | 发送原始的 JSON 数据 |


### x discord send --raw

发送原始的 JSON 数据


- **例子**:

发送 markdown 消息到 Discord 群

```sh
x discord send --raw - <<A
  {
      "msgtype": "markdown",
      "markdown": {
          "content": ""
      }
  }
  A

```

从文件中读取 JSON 数据并发送消息

```sh
cat markdown.json | x discord send --raw -
```

- **使用**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发送的原始 JSON 消息内容，可以使用 "-" 从标准输入读取 JSON 数据 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json`, `-j` | 以 JSON 格式输出 |
| `--webhook` | 指定群机器人发送消息所用的 webhook |
