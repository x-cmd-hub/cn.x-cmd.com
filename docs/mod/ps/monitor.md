---
url: /mod/ps/monitor.md
---
# x ps monitor

每秒轮询单个进程的 CPU / 内存使用情况，最后输出 YAML 摘要（cpu / rss_kb / threads 以及 Linux 下的 children，含 min/max/avg）。默认采样 5 次；-c 0 表示持续运行直到 Ctrl-C 或进程退出。

## 例子

Example: 监控 PID 1234，默认采样 5 次

```sh
x ps monitor 1234
```

Example: 采样 60 次（约 1 分钟）

```sh
x ps monitor --count 60 1234
```

Example: 持续采样，按 Ctrl-C 退出

```sh
x ps monitor --count 0 1234
```

## 使用

```sh
x ps monitor <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标进程 ID |
