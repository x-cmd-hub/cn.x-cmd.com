---
url: /mod/sleep.md
---
# x sleep

暂停执行指定的时间，或安排周期性任务。

支持人类可读的时间格式，如 1s、1m、1h、1d。

还提供 beacon 用于周期性输出时间戳，以及 schd 用于定时执行命令。


::: tip 时间格式：s（秒）、m（分钟）、h（小时）、d（天）
示例：30s、5m、2h、1d
:::


## 例子

示例：暂停 5 秒

```sh
x sleep 5s
```

示例：暂停 30 秒

```sh
x sleep 30s
```

示例：暂停 1 分钟

```sh
x sleep 1m
```

示例：暂停 1 分钟后执行命令

```sh
x sleep 1m echo "Hello"
```

示例：暂停 5 分钟

```sh
x sleep 5m
```

示例：暂停 1 小时

```sh
x sleep 1h
```

示例：暂停 2 小时

```sh
x sleep 2h
```

示例：暂停 1 天

```sh
x sleep 1d
```

示例：暂停复合时间（1小时30分钟）

```sh
x sleep 1h 30m
```

示例：每 5 秒输出时间戳（无限循环）

```sh
x sleep beacon
```

示例：每秒输出时间戳

```sh
x sleep beacon 1s
```

示例：每 10 秒输出时间戳

```sh
x sleep beacon 10s
```

示例：每分钟输出时间戳

```sh
x sleep beacon 1m
```

示例：每 5 秒执行命令（无限循环）

```sh
x sleep schd -i 5s echo "tick"
```

示例：每 5 秒执行命令，共 10 次

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

示例：每分钟运行 ls（无限循环）

```sh
x sleep schd -i 1m -- ls -la
```

示例：每 10 秒运行测试，共 5 次

```sh
x sleep schd -i 10s -n 5 -- make test
```

示例：每小时运行备份脚本

```sh
x sleep schd -i 1h -- backup.sh
```

示例：暂停后链式执行另一个命令

```sh
x sleep 5s && echo "Done"
```

示例：在循环中使用带计数器

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x sleep beacon](/mod/sleep/beacon.md) | 周期性输出时间戳（无限循环，按 Ctrl-C 停止） |
| [x sleep schd](/mod/sleep/schd.md) | 按指定间隔定时执行命令 |
