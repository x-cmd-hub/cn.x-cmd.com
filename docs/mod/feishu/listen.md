---
url: /mod/feishu/listen.md
---
# x feishu listen

长轮询监听飞书消息


::: tip 监听模式有两种：
1. --admin — 单聊模式（默认），监听机器人创建者与机器人之间的单聊
2. --group — 群聊模式，不指定 chat_id 则自动获取所有群列表并监听每个群
:::

::: tip 输出方式有两种：
1. --fp — 将接收到的消息保存到数据文件（默认路径 ~/.x-cmd-feishu/data_&lt;chat_id&gt;.tsv）
2. --json — 以 JSON 格式输出消息到标准输出
:::


## 例子

启动长轮询监听飞书消息（单聊模式）

```sh
x feishu listen
```

以单聊模式监听

```sh
x feishu listen --admin
```

以群聊模式监听所有群的消息

```sh
x feishu listen --group
```

以群聊模式监听指定群的消息

```sh
x feishu listen --group <chat_id>
```

启动监听并保存消息到数据文件

```sh
x feishu listen --fp
```

以 JSON 格式输出消息

```sh
x feishu listen --json
```

## 使用

```sh
x feishu listen [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--group` |  | 以群聊模式监听，不提供 chat_id 则自动获取所有群列表并监听每个群 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--admin` | 以单聊模式监听 |
| `--fp` | 将接收到的消息保存到数据文件 |
| `--json` | 以 JSON 格式输出消息 |
