---
url: /mod/uptime.md
---
# x uptime

增强版 `uptime` 命令，提供结构化 YAML 输出。

显示系统运行时间、当前登录用户数和负载平均值（1/5/15分钟）。

支持原生 uptime、busybox 和 cosmo（Windows）后端。



负载平均值反映系统繁忙程度——等待 CPU 或 I/O 的进程数。

三个数值分别表示短期（1分钟）、中期（5分钟）和长期（15分钟）趋势。


::: tip Windows 系统默认没有 uptime 命令，x uptime 会自动使用 cosmo 二进制实现。
使用 `x cosmo -h` 查看 cosmo 更多信息。
:::


## 例子

以 YAML 格式显示系统运行时间和负载（默认）

```sh
x uptime
```

显示原始 uptime 命令输出

```sh
x uptime --raw
```

显示系统运行秒数

```sh
x uptime get
```

显示开机以来累计空闲秒数（所有核心总和）

```sh
x uptime idle
```

显示运行时间、核心数和空闲百分比

```sh
x uptime summary
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x uptime get](/mod/uptime/get.md) | 打印系统运行时间（秒） |
| [x uptime get_](/mod/uptime/get_.md) | 内部接口，通过变量 x_ 返回运行秒数 |
| [x uptime idle](/mod/uptime/idle.md) | 打印开机以来累计空闲秒数（所有核心总和） |
| [x uptime idle_](/mod/uptime/idle_.md) | 内部接口，通过变量 x_ 返回空闲秒数 |
| [x uptime summary](/mod/uptime/summary.md) | 显示系统运行时间、CPU 核心数和空闲百分比 |
