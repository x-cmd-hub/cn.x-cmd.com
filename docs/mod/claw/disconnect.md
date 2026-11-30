---
url: /mod/claw/disconnect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> disconnect

断开指定 IM 平台及会话的连接，停止对应的消息监听。支持同时断开多个平台。

## 例子

场景: 临时断开微信、Telegram 和飞书群聊，保留服务本身运行

```sh
x claw disconnect weixin telegram feishu:groups
```

场景: 仅断开飞书指定群聊，不影响其他群或平台

```sh
x claw disconnect feishu:oc_xxx
```

场景: 完全断开微信的所有连接

```sh
x claw disconnect weixin
```

## 使用

```sh
x claw disconnect <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | IM 平台标识，可指定多个。格式与 connect 一致：`im` 或 `im:chatid`。
省略 chatid 时断开该平台的所有连接。
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |
