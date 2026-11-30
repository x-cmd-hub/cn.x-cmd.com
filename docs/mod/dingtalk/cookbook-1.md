---
url: /mod/dingtalk/cookbook-1.md
---

# x dingtalk - 使用钉钉群机器人发送消息

## 初始化配置，设置 webhook URL

要开始使用钉钉群机器人发送消息，首先需要获取 Webhook URL。请按照以下步骤进行操作：

::::ul
:::li 添加机器人
在你的钉钉群中，点击右上角的 "..." 按钮
:::

:::li 选择智能群助手
选择 "智能群助手" -> "添加机器人"
:::

:::li 创建自定义机器人
选择 "自定义机器人"，并按照提示完成创建。创建成功后，即可在该机器人详情页找到 webhook URL
:::
::::

获取到 Webhook URL 后，可以使用 `init` 命令，将 webhook URL 粘贴到指定位置，即可快速完成初始化配置。

```sh
x dingtalk init
```

**image demo**

此外，你还可以通过运行以下命令来添加 Webhook URL：

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## 发送简单文本消息

完成初始化配置后，只需要指定消息类型和内容即可轻松地将消息发送到群聊中。

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

**image demo**

## 发送 markdown 消息

如果你希望以更具格式化的方式发送消息，可以使用 Markdown 格式。

```sh
x dingtalk send --markdown --title "x-cmd 新版本发布" "## ✅  x-cmd 新版本 v1.0.0 发布成功 <at>所有人</at>\n已安装 **x-cmd** 的用户，快使用 `x upgrade` 升级吧！\n>官网: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
注意：钉钉的Markdown语法可能与其他平台略有不同，`@所有人` 需要使用 `<at>所有人</at>` 或类似的语法
:::

**image demo**

## 发送链接消息

钉钉也支持发送链接消息，方便用户快速访问相关资源。

```sh
x dingtalk send --link \
  --title "x-cmd 官网" \
  --url "https://x-cmd.com" \
  --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
  --text "欢迎访问 x-cmd 官网！"
```

**image demo**

## 发送富文本消息 (ActionCard)

钉钉的富文本消息通常以 ActionCard 的形式呈现，可以包含按钮等交互元素。

```sh
x dingtalk send --sing_action \
  --title "x-cmd 新版本发布" \
  --text "x-cmd 发布了新版本，快去升级吧！" \
  --btn "查看详情" "https://x-cmd.com"
```

::: tip
这里展示了单按钮的 ActionCard，也可以使用 `--multi_action` 发送多按钮的 ActionCard
:::

**image demo**

## 使用不同的群机器人发送消息

`x dingtalk` 同样支持使用不同的群机器人发送消息，方法与 `x qywx` 类似，可以使用 `--webhook` 参数临时指定 webhook URL，或者通过配置文件管理多个机器人。 (配置文件部分内容与qywx相同，可以参考qywx章节)

通过以上步骤，你就可以轻松地使用 `x dingtalk` 向你的钉钉群发送各种类型的消息了。记得替换示例中的图片路径为实际有效的图片链接。
