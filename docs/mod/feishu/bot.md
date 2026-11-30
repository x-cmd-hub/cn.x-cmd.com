---
url: /mod/feishu/bot.md
---
# x feishu bot

使用飞书群机器人（webhook）发送消息

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x feishu bot send](#x-feishu-bot-send) | 使用飞书群机器人（webhook）发送消息 |


### x feishu bot send

使用飞书群机器人（webhook）发送消息


- **例子**:

发送文本消息到飞书群

```sh
x feishu bot send --text "x-cmd 新版本发布成功"
```

发送一个标题为 "Demo of Feishu"，链接到 "https://x-cmd.com/mod/feishu" 的消息

```sh
x feishu bot send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x feishu bot send --raw](#x-feishu-bot-send-raw) | 发送原始的 JSON 数据 |
| [x feishu bot send --text](#x-feishu-bot-send-text) | 发送文本消息 |
| [x feishu bot send --richtext](#x-feishu-bot-send-richtext) | 发送富文本消息，由文字，图片，超链接组成 |
| [x feishu bot send --image](#x-feishu-bot-send-image) | 发送图片消息 |
| [x feishu bot send --share_chat](#x-feishu-bot-send-share-chat) | 分享群名片 |


### x feishu bot send --raw

发送原始的 JSON 数据


- **例子**:

发送文本消息到飞书群

```sh
x feishu send --raw - <<A
  {
      "msgtype": "text",
      "text": {
          "content": "<content>"
      }
  }
  A
```

从文件中读取 JSON 数据并发送消息

```sh
cat markdown.json | x feishu send --raw -
```

- **使用**:

```sh
x feishu bot send --raw <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发送的原始 JSON 消息内容，可以使用 "-" 从标准输入读取 JSON 数据 |


### x feishu bot send --text

发送文本消息


- **例子**:

发送文本消息到飞书群

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

- **使用**:

```sh
x feishu bot send --text <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文本消息内容 |


### x feishu bot send --richtext

发送富文本消息，由文字，图片，超链接组成


- **例子**:

发送一个标题为 "Demo of Feishu"，链接到 "https://x-cmd.com/mod/feishu" 的消息

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **使用**:

```sh
x feishu bot send --richtext
```

### x feishu bot send --image

发送图片消息


- **例子**:

发送本地图片到你的飞书

```sh
x feishu send --image --image_key "img_v2_41d7c836-04c1-4632-8ec6-4603707c098g"
```

- **使用**:

```sh
x feishu bot send --image
```

### x feishu bot send --share_chat

分享群名片



::: tip
群 ID 获取说明：https://open.feishu.cn/document/server-docs/group/chat/chat-id-description
:::


- **例子**:

发送群名片到你的飞书

```sh
x feishu send --share_chat --chat_id "oc_188b4521bd02781bef7928bf159d7f11"
```

- **使用**:

```sh
x feishu bot send --share_chat
```