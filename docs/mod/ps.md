---
url: /mod/ps.md
---
# x ps

ps 进程状态查看工具，用于显示当前系统中运行的进程信息。

支持交互式查看、多种格式输出（CSV、JSON、TSV）等功能。

## 例子

Example: 以交互式 csv app 查看进程

```sh
x ps
```

Example: 使用 fzf 交互式查看进程

```sh
x ps fz
```

Example: 获取当前进程启动时间

```sh
x ps stime
```

Example: 获取 PID 1234 的启动时间

```sh
x ps stime 1234
```

Example: 以 CSV 格式输出

```sh
x ps --csv
```

Example: 将 ps 数据转换为 JSON 格式

```sh
ps -ef | x ps --tojson
```

Example: 以 JSON 格式输出进程信息

```sh
x ps --json
```

Example: 将 ps aux 输出转换为 CSV

```sh
ps aux | x ps --tocsv
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ps fz](/mod/ps/fz.md) | 使用 fzf 交互式查看进程 |
| [x ps stime](/mod/ps/stime.md) | 获取进程启动时间（时间戳） |
| [x ps tree](/mod/ps/tree.md) | 使用 BFS 遍历显示进程树。

支持多种输出格式，并可根据 stdout 自动检测。 |
| [x ps monitor](/mod/ps/monitor.md) | 每秒轮询单个进程的 CPU / 内存使用情况，最后输出 YAML 摘要（cpu / rss_kb / threads 以及 Linux 下的 children，含 min/max/avg）。默认采样 5 次；-c 0 表示持续运行直到 Ctrl-C 或进程退出。 |
| [x ps --tocsv](/mod/ps/--tocsv.md) | 将 ps 数据转换成 CSV 格式 |
| [x ps --tojson](/mod/ps/--tojson.md) | 将 ps 数据转换成 JSON 格式 |
