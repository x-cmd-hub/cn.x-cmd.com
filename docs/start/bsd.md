---
url: /start/bsd.md
---

# BSD

🎯 本文档介绍如何在 `FreeBSD`、`OpenBSD`、`NetBSD` 等 `BSD` 系统中安装 `x-cmd`。

:::warning
`x-cmd` 对 `BSD` 系统的支持尚在研发当中
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

状态：能安装成功，但部分模块无法正常运行。

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

状态：
- 需要适配 `tar` 命令解压问题
- OpenBSD 采用 ksh，暂时不提供库级别支持；当前会自动下载 portable bash 作为运行时

## NetBSD

状态：还需要准备开发环境。

## FAQ

:::details SSH 远程投放安装 {open}
如果你采用 ssh 远程到目标主机，可以采用 ssh 远程安装方式。

基本原理是通过 scp 将 x-cmd 的 all-in-one 安装包投送到远程服务器的用户目录中, 并触发以解压和自动配置。
:::
