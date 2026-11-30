---
url: /mod/dns/set.md
---
# x dns set

设置 DNS 服务器（无 target 时系统级；有 target 时针对该 target）


::: tip 无 target 时系统级：macOS 走 `scutil`，Windows 走所有物理网卡，
Linux 三层 fallback：NetworkManager → systemd-resolved → /etc/resolv.conf。

有 target 时 per-target：macOS 走 `networksetup`，Linux 走 `nmcli`，

Windows 走 `Set-DnsClientServerAddress`。

自动识别 IPv4 / IPv6 地址。需要 root 权限（sudo）。
:::


## 使用

```sh
x dns set [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--file` | 直接写入 /etc/resolv.conf（仅 Linux，绕过 NetworkManager） |
| `--dry-run` | 打印将运行的命令但不执行 |
| `--no-ipv4` | 跳过 IPv4 服务器 |
| `--no-ipv6` | 跳过 IPv6 服务器 |
