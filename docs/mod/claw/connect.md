---
url: /mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

连接指定 IM 平台及会话，激活消息监听通道。支持同时连接多个平台。


::: tip
连接前会自动确保对应 IM 的后台服务已启动（如飞书机器人服务、微信消息订阅等）。连接后会自动启动对应的 IM 后台服务，断开会自动停止。
:::

::: tip
连接飞书群时，chatid 格式为 oc_ 开头的群 ID。可通过 `x feishu group ls` 查看可用群列表及其 ID。连接前需先确保飞书应用已配置完成（x feishu init）。
:::

::: tip
查看当前活跃连接：`x claw connect --ls`
:::


## 例子

场景: 服务已启动后，一次性连接微信、Telegram 和飞书所有群聊

```sh
x claw connect weixin telegram feishu:groups
```

场景: 单独连接飞书指定群聊（用于按需接入特定讨论组）

```sh
x claw connect feishu:oc_xxx
```

场景: 单独连接微信，适合仅启用单一平台的场景

```sh
x claw connect weixin
```

场景: 查看当前有哪些 IM 连接处于活跃状态

```sh
x claw connect --ls
```

## 使用

```sh
x claw connect [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | IM 平台标识，可指定多个。格式为 `im` 或 `im:chatid`。
weixin、telegram、qywx 直接写名称即可；feishu 需要指定 chatid，如 `feishu:groups` 或 `feishu:oc_xxx`。
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ls` | 列出当前已激活的连接 |
