---
url: /mod/timeout.md
---
# x timeout

`timeout` 命令的便携封装，自动处理 busybox/cosmo 回退。

支持信号选择、超时后强制终止、详细模式、前台模式和保留退出状态。


::: tip
如果需要对 shell 函数设置超时（而非外部命令），请使用 `tmo` 模块
:::

::: tip
时间格式：1s、1m、1h、1d（秒、分、时、天）
:::

::: tip
如果命令在超时前完成，退出码为命令本身的退出状态
:::


## 例子

示例: 以 10 秒超时运行命令

```sh
x timeout 10s command arg1 arg2
```

示例: 以 30 秒超时运行脚本，发送 TERM 信号

```sh
x timeout -s TERM 30s ./script.sh
```

示例: 以 30 秒超时运行脚本，超时后 5 秒强制终止

```sh
x timeout -k 5s 30s ./script.sh
```

示例: 超时运行命令，显示详细信息

```sh
x timeout --verbose 10s ping example.com
```

示例: 超时运行命令，保留命令的退出状态

```sh
x timeout --preserve-status 60s some_command
```

## 使用

```sh
x timeout [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-s`, `--signal` |  | 指定超时时要发送的信号 |
| `-k`, `--kill-after` |  | 超时后等待一定时间再强制杀死进程 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--verbose`, `-v` | 显示详细输出 |
| `--preserve-status` | 保留命令的退出状态（即使超时） |
