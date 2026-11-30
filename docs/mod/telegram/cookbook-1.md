---
url: /mod/telegram/cookbook-1.md
---

# x telegram - 使用 Telegram 群机器人发送消息

## 初始化配置，设置 webhook URL

要开始使用 Telegram 机器人发送消息，首先需要获取你的 Bot Token 和 Chat ID。请按照以下步骤进行操作：

::::ol
:::li 创建 Telegram Bot
在 Telegram 中搜索 `BotFather` 并按照其指示创建一个新的 Bot。你将获得一个唯一的 Bot Token
:::

:::li 获取 Chat ID
可以使用一些在线工具或 Telegram Bot API 来获取你的目标群组或频道的 Chat ID。Chat ID 是一个数字，用于标识你的目标群组或频道
:::
::::

获取到 Bot Token 和 Chat ID 后，可以使用 `init` 命令，或者 `--cfg` 命令来完成初始化配置。`init` 命令将引导你逐步输入信息。

```sh
x telegram init
```

**image demo**

::: tip
你也可以直接使用 --cfg 命令添加 Bot Token 和 Chat ID
:::

你也可以直接使用 `--cfg` 命令添加 Bot Token 和 Chat ID：

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## 发送简单文本消息

完成初始化配置后，你可以发送简单的文本消息：

```sh
x telegram send --text "x-cmd 新版本发布成功"
```

**image demo**

## 发送图片消息

发送图片消息需要指定图片文件路径：

```sh
x telegram send --image --file_path ./image.jpg
```

**image demo**

## 发送其他类型的消息

`x telegram` 支持发送多种类型的消息，包括：视频、音频、文档等等。  请参考 `x telegram --help` 获取完整的命令列表和参数说明。  例如发送视频：

```sh
x telegram send --video --file_path ./video.mp4
```

## 使用不同的机器人或群组发送消息

`x telegram` 可以管理多个机器人和群组的配置。

### 使用 `--token` 和 `--chat_id` 参数

你可以临时指定不同的 Bot Token 和 Chat ID 来发送消息：

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "A test message"
```

**image demo**

### 使用配置文件 Profile

类似于 `qywx`，你可以创建配置文件来管理多个机器人和群组。

首先，创建一个名为 `mybot` 的 Profile，并将 Bot Token 和 Chat ID 保存到该 Profile 中：

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

然后，你可以使用 `mybot` Profile 发送消息：

```sh
x telegram :mybot send --text "A test message from mybot"
```

**image demo**

::: warning
记住替换 `<your_bot_token>` 和 `<your_chat_id>` 为你实际的 Bot Token 和 Chat ID
:::
