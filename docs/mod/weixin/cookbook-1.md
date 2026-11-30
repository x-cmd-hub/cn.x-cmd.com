---
url: /mod/weixin/cookbook-1.md
---

# x weixin - 接入微信 ClawBot 机器人

作为一个开发者，最消磨意志的时刻，不是修 Bug，而是等。

等 Agent 跑完任务，等一个几百 GB 的数据库迁移，等一个极其缓慢的编译打包。时不时就要看一眼，生怕进程在中途某个节点报错断掉。
如果你还同时开着好几个实验，最痛苦的就是在十几个 Tab 之间来回切换检查进度。

`x weixin` 专为 Agent 和 自动化流程设计，让你的 Agent、自动化操作在任务结束时，把执行报告、生成的图表、甚至是异常截图，直接推送到你的手机微信。

![x weixin send](/image/mod/weixin_send.1.webp)

## 典型场景

当你的 Claude Code、Codex 等 Agent 跑完任务时，直接发个微信通知自己，再也不用盯着屏幕。

```bash
# 任务执行成功后通知
x weixin send --text "✅ 任务已完成"
```

集成到 CI/CD 流水线，代码部署、测试结果实时推送，团队协作更高效。

```bash
# 部署成功后通知
x weixin send --text "🚀 项目已部署成功，版本：v1.2.3"
```

## 初始化配置

在使用 `x weixin` 之前，需要先完成机器人账号的授权。
运行以下命令，使用微信扫描弹出的二维码即可。

```sh
x weixin login
```

登录成功后，凭证会自动保存到本地，后续使用无需重复登录。

![x weixin login](/image/mod/weixin_login.webp)

## 发送多媒体消息

除了文本消息外，`x weixin` 还支持发送图片、文件、视频。

```bash
x weixin send --image ./assets/logo.png
x weixin send --file ./reports/weekly_summary.pdf
x weixin send --video ./demo/video.mp4
```

## 消息监听：实现自动化交互

`x weixin` 还实现了消息监听功能。通过长轮询方式，你可以实时获取发送给微信机器人的消息，从而实现各种自动化交互。

```sh
x weixin listen poll
```

当你启动消息监听后，机器人会持续监听收到的消息。你可以根据接收到的消息内容，编写脚本实现自动回复、触发其他操作等功能。

![x weixin send](/image/mod/weixin_send.2.webp)

## 更多探索

`x weixin` 还提供了其他实用功能：

::::ul
:::li 配置管理 (`--cfg`)
管理机器人的配置信息，包括 token、默认参数等
:::

:::li Profile 管理 (`--cur`)
为不同的使用场景创建独立的配置Profile
:::

:::li 快捷发送 (`send`)
`x weixin send` 是 `x weixin bot send` 的简写形式
:::
::::
