---
url: /mod/arp.md
---
# x arp

该模块用于显示本地系统的 ARP 缓存表，支持 CSV、TSV 和 TUI 应用三种输出格式。

TSV/CSV 的表头信息为: mac, ip, suspicious, if, scope, type, vendor

## 例子

等同于 'x arp --auto', 在该模式下: 若标准输出连接到终端，则以交互模式启动；否则以 TSV 格式输出。

```sh
x arp
```

显示所有的 ARP 表，包括 MAC 地址为 incomplete 的条目

```sh
x arp --all
```

不显示 mac 地址对应的制造商或组织信息

```sh
x arp --no-vendor
```

以 CSV 格式输出 ARP 缓存表

```sh
x arp --csv
```

以 TSV 格式输出 ARP 缓存表

```sh
x arp --tsv
```

以 TUI 应用方式查看 ARP 缓存表

```sh
x arp --app
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x arp ls](/mod/arp/ls.md) | 获取 ARP 表 |
