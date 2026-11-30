---
url: /mod/dns.md
---
# x dns

DNS（域名系统）配置管理工具。

查看当前 DNS 设置、列出可用的 DNS 服务器、

以及刷新系统上的 DNS 缓存。

## 例子

示例: 显示当前 DNS 配置

```sh
x dns
```

示例: 查看详细的当前 DNS 设置

```sh
x dns current
```

示例: 列出所有可用的 DNS 服务器

```sh
x dns ls
```

示例: 以 JSON 格式列出 DNS 服务器

```sh
x dns ls --json
```

示例: 管道输出（输出非 TTY 时自动回退为 TSV）

```sh
x dns ls | cat
```

示例: 刷新系统 DNS 缓存

```sh
x dns refresh
```

示例: 重新加载 DNS 配置（不改变配置，仅让服务重读）

```sh
x dns reload
```

示例: 设置系统级 DNS（默认行为；scutil / 所有网卡 / Linux 三层 fallback）

```sh
x dns set 8.8.8.8 1.1.1.1
```

示例: 给特定的 service / connection / interface 设置 DNS

```sh
x dns set Wi-Fi 8.8.8.8 8.8.4.4
```

示例: 直接写入 /etc/resolv.conf（仅 Linux；容器、chroot 场景）

```sh
x dns set --file 8.8.8.8
```

示例: 预览将运行的命令但不执行

```sh
x dns set --dry-run 8.8.8.8
```

示例: 还原系统级 DNS 为 DHCP

```sh
x dns reset
```

示例: 还原特定 service / connection / interface 为 DHCP

```sh
x dns reset Wi-Fi
```

示例: 将当前 DNS 状态保存为 home-router

```sh
x dns backup home-router
```

示例: 从 home-router 备份还原 DNS

```sh
x dns restore home-router
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x dns current](/mod/dns/current.md) | 查看当前 DNS 配置信息 |
| [x dns ls](/mod/dns/ls.md) | 列出可用的 DNS 服务器地址 |
| [x dns refresh](/mod/dns/refresh.md) | 刷新 DNS 响应缓存 |
| [x dns reload](/mod/dns/reload.md) | 重新加载 DNS 配置（让服务重读配置） |
| [x dns set](/mod/dns/set.md) | 设置 DNS 服务器（无 target 时系统级；有 target 时针对该 target） |
| [x dns reset](/mod/dns/reset.md) | 还原 DNS 为自动 / DHCP 默认值（无 target 时系统级；有 target 时针对该 target） |
| [x dns backup](/mod/dns/backup.md) | 将当前 DNS 状态保存到命名备份 |
| [x dns restore](/mod/dns/restore.md) | 从之前的备份还原 DNS |
