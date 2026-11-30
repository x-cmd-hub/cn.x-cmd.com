---
url: /mod/tmo.md
---
# x tmo

tmo 模块用于在指定超时时间内执行命令。超时后，目标进程及其所有子进程将被强制终止。

## 例子

10 秒后超时，中断 sleep 5

```sh
x tmo 10 sleep 5
```

## 使用

```sh
x tmo
```