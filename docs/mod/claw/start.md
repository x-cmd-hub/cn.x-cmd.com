---
url: /mod/claw/start.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> start

启动 x claw 后台服务


::: tip 仅启动 x-claw-service 后台服务，不会自动连接任何 IM 平台。
启动后可通过 `x claw connect <im>` 连接指定平台，例如：

  x claw connect weixin

  x claw connect telegram

  x claw connect qywx

  x claw connect feishu:groups

  x claw connect feishu:oc_xxx

如果启动时检测到有已激活的 IM 聊天，服务心跳会自动保持其连接；

如果没有，会提示一个推荐的可连接平台。
:::


## 例子

场景: 启动 claw 后台服务

```sh
x claw start
```

场景: 启动后手动连接微信

```sh
x claw connect weixin
```

场景: 启动后手动连接飞书所有群聊

```sh
x claw connect feishu:groups
```

## 使用

```sh
x claw start
```