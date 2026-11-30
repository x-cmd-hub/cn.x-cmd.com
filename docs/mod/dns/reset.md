---
url: /mod/dns/reset.md
---
# x dns reset

还原 DNS 为自动 / DHCP 默认值（无 target 时系统级；有 target 时针对该 target）


::: tip 清除手动设置的 DNS，恢复从 DHCP / Router 接收的 DNS。
无 target 时系统级还原，有 target 时只还原该 target。
:::


## 使用

```sh
x dns reset
```