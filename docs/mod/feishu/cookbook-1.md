---
url: /mod/feishu/cookbook-1.md
---

# x feishu - 使用飞书群机器人发送消息

## 初始化配置，设置 webhook URL

要开始使用飞书群机器人发送消息，首先需要获取 Webhook URL。请按照以下步骤进行操作：

::::ol
:::li 添加机器人
在你的飞书群中，点击右上角的 "..." 按钮
:::

:::li 选择添加机器人
选择 "添加机器人"
:::

:::li 选择自定义机器人
选择 "自定义机器人"
:::

:::li 创建并获取 URL
创建成功后，即可在该机器人详情页找到 webhook URL (注意选择 `v3` 版本的机器人)
:::
::::

获取到 Webhook URL 后，可以使用 `init` 命令，将 webhook URL 粘贴到指定位置，即可快速完成初始化配置。

```sh
x feishu init
```

**image demo**

此外，你还可以通过运行以下命令来添加 Webhook URL：

```sh
x feishu --cfg webhook=<webhook_URL>
```

## 发送简单文本消息

完成初始化配置后，只需要指定消息类型和内容即可轻松地将消息发送到群聊中。

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

**image demo**

## 发送富文本消息

飞书机器人支持发送富文本消息，包含文本、图片、链接等。

```sh
x feishu send --richtext \
   --title "Demo of feishu"  \
   --text "Welcome to x-cmd's website for details." \
   --url "website" "https://x-cmd.com/mod/feishu"
```

**image demo**

## 发送图片消息

你可以通过 `image_key` 发送图片消息，`image_key` 需要通过飞书的图片上传接口获取。

```sh
x feishu send --image --image_key <image_key>
```

**image demo**

## 发送分享群名片消息

你可以分享群名片到飞书群。

```sh
x feishu send --share_chat --chat_id <chat_id>
```

**image demo**

## 使用不同的群机器人发送消息

`x feishu` 可以根据需要选择不同的群机器人发送消息。

### 使用 `--webhook` 参数

如果你想临时使用其他群机器人的 Webhook URL，可以使用 `--webhook` 参数。

```sh
x feishu send --text --webhook <webhook> "A test"
```

**image demo**

### 使用配置文件 Profile

此外，你还可以通过配置文件来管理不同的群机器人。
首先，创建一个名为 `xbot` 的 Profile，并将指定的 `<webhook>` 保存到该 Profile 中:

```sh
x feishu --cfg set --profile xbot webhook=<webhook>
```

然后，你可以使用 `xbot` Profile 中配置的 Webhook URL 发送消息：

```sh
# `:` 前缀用于指定要使用的 Profile
x feishu :xbot send --text "A test"
```

**image demo**

通过这种方式，你可以快速切换到其他机器人，而无需修改全局配置。

::: warning
请记得替换所有 `/image/mod/feishu.*.webp` 为实际的图片路径和文件名
:::
