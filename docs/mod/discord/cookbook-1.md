---
url: /mod/discord/cookbook-1.md
---

# x discord - 使用 Discord 群机器人发送消息

## 初始化配置，设置 webhook URL

要开始使用 Discord 群机器人发送消息，首先需要获取 Webhook URL。请按照以下步骤进行操作：

::::ol
:::li 进入频道设置
在你的 Discord 服务器中，找到你想要发送消息的频道
:::

:::li 打开设置
点击频道右上角的齿轮图标（设置）
:::

:::li 创建 Webhook
在左侧菜单中选择"Webhook" -> 点击"创建Webhook"
:::

:::li 配置并保存
为你的Webhook设置名称和头像（可选），然后点击"创建"。你将看到生成的 Webhook URL
:::
::::

获取到 Webhook URL 后，可以使用 `init` 命令，将 webhook URL 粘贴到指定位置，即可快速完成初始化配置。

```sh
x discord init
```

**discord image demo**

::: tip
你也可以通过运行以下命令来添加 Webhook URL
:::

你也可以通过运行以下命令来添加 Webhook URL：

```sh
x discord --cfg webhook=<webhook_URL>
```

## 发送简单文本消息

完成初始化配置后，只需要指定消息内容即可轻松地将消息发送到 Discord 频道中。

```sh
x discord send --text "x-cmd 新版本发布成功!"
```

**discord image demo**

## 发送嵌入式消息 (Card)

Discord 支持更丰富的消息类型，例如嵌入式消息 (Card)，可以包含标题、描述、图片、字段等信息。

```sh
x discord send --card \
  --username "x-cmd Bot" \
  --avatar_url "https://example.com/avatar.png" \
  --title "新版本发布!" \
  --description "x-cmd 新版本 v1.0.0 发布成功！" \
  --url "https://x-cmd.com" \
  --color 16711680  # 红色
```

**discord image demo**

## 发送文件

你可以使用 `--file` 参数发送本地文件到 Discord 频道。

```sh
x discord send --file --file_path ./my_image.png
```

**discord image demo**

## 使用不同的群机器人发送消息

`x discord` 可以根据需要选择不同的群机器人发送消息。

### 使用 `--webhook` 参数

如果你想临时使用其他群机器人的 Webhook URL，可以使用 `--webhook` 参数。

```sh
x discord send --text --webhook <webhook> "A test"
```

**discord image demo**

### 使用配置文件 Profile

::: tip
通过配置文件来管理不同的 Discord 机器人
:::

你还可以通过配置文件来管理不同的 Discord 机器人。
首先，创建一个名为 `mybot` 的 Profile，并将指定的 `<webhook>` 保存到该 Profile 中:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

然后，你可以使用 `mybot` Profile 中配置的 Webhook URL 发送消息：

```sh
# `:` 前缀用于指定要使用的 Profile
x discord :mybot send --text "A test"
```

**discord image demo**

通过这种方式，你可以快速切换到其他机器人，而无需修改全局配置。
