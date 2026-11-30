---
url: /mod/qywx/cookbook-1.md
---

# x qywx - 使用群机器人发送消息

## 初始化配置，设置 webhook URL

要开始使用群机器人发送消息，首先需要获取 Webhook URL。请按照以下步骤进行操作：

::::ul
:::li 添加机器人
在你的企业微信群中，点击右上角的 "..." 按钮
:::

:::li 选择添加群机器人
选择 "添加群机器人"
:::

:::li 获取 Webhook URL
创建成功后，即可在该机器人详情页找到 webhook URL
:::
::::

获取到 Webhook URL 后，使用 `init` 命令，将 webhook URL 粘贴到指定位置，即可快速完成初始化配置。

```sh
x qywx init
```

![x qywx init](/image/mod/qywx.init.webp)

::: tip
你还可以通过运行以下命令来添加 Webhook URL
:::

此外，你还可以通过运行以下命令来添加 Webhook URL：

```sh
x qywx --cfg webhook=<webhook_URL>
```

## 发送简单文本消息

完成初始化配置后，只需要指定消息类型和内容即可轻松地将消息发送到群聊中。

```sh
x qywx send --text "x-cmd 新版本发布成功"
```

![x qywx send --text](/image/mod/qywx.1_1.webp)
![text](/image/mod/qywx.1_2.webp)

## 发送 markdown 消息

如果你希望以更具格式化的方式发送消息，可以使用 Markdown 格式。

```sh
x qywx send --markdown '## ✅  x-cmd 新版本 v1.0.0 发布成功 <@all>
已安装 **x-cmd** 的用户，快使用 `x upgrade` 升级吧！
>官网: [https://x-cmd.com](https://x-cmd.com)
>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)'
```

![x qywx send --markdown](/image/mod/qywx.2_1.webp)
![markdown](/image/mod/qywx.2_2.webp)

## 发送富文本消息

如果你想发送包含图片和链接的富文本消息，可以使用以下命令：

```sh
x qywx send --richtext \
   --title "Demo of qywx"  \
   --url "https://x-cmd.com/mod/qywx" \
   --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
   --description "Welcome to x-cmd's website for details."
```

![x qywx send --richtext](/image/mod/qywx.3_1.webp)
![richtext](/image/mod/qywx.3_2.webp)

## 使用不同的群机器人发送消息

`x qywx` 可以根据需要选择不同的群机器人发送消息。

### 使用 `--webhook` 参数

如果你想临时使用其他群机器人的 Webhook URL，可以使用 `--webhook` 参数。

```sh
x qywx send --text --webhook <webhook> "A test"
```

![x qywx send --webhook](/image/mod/qywx.4_1.webp)

### 使用配置文件 Profile

此外，你还可以通过配置文件来管理不同的群机器人。
首先，创建一个名为 xbot 的 Profile，并将指定的 `<webhook>` 保存到该 Profile 中:

```sh
x qywx --cfg set --profile xbot webhook=<webhook>
```

然后，你可以使用 `xbot` Profile 中配置的 Webhook URL 发送消息：

```sh
# `:` 前缀用于指定要使用的 Profile
x qywx :xbot send --text "A test"
```

![x qywx :xbot](/image/mod/qywx.5_1.webp)
![xbot](/image/mod/qywx.5_2.webp)

通过这种方式，你可以快速切换到其他机器人，而无需修改全局配置。
