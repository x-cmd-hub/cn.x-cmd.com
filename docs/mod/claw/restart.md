---
url: /mod/claw/restart.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> restart

重启 x claw 后台服务，重新连接 IM 平台


::: tip 重启 x-claw-service 后台服务，并自动恢复所有已激活的 IM 连接。
如果没有已激活的 IM 聊天，重启后不会自动连接任何平台。

连接/断开 IM 请使用 `x claw connect <im>` / `x claw disconnect <im>`。
:::


## 例子

场景: 重启服务并恢复已激活的 IM 连接

```sh
x claw restart
```

场景: 修改配置后重启整个网关

```sh
x claw restart
```

## 使用

```sh
x claw restart
```