---
url: /mod/uptime/idle.md
---
# x uptime idle

打印开机以来累计空闲秒数（所有核心总和）


::: tip
Linux 直接读 /proc/uptime；macOS 通过 Python 调用 Mach API host_processor_info 精确获取
:::


## 使用

```sh
x uptime idle
```