---
url: /mod/cron.md
---
# x cron

轻量级 Cron 定时任务管理模块，支持添加、删除、列表、匹配测试。

通过命名空间隔离任务，支持按命名空间设定时区。

支持标准 cron 时间格式（分钟 小时 日 月 星期）。

每个任务以目录形式存储，包含 cron 表达式、cmd 命令及可选 desc 描述。


::: tip 三者分工：cron 是循环定时任务调度（cron mission，内含多个 job）；bgjob 是一次性后台任务（run and finish）；worker 是常驻后台进程管理（如守护服务）。
完整对比参见 x bgjob --help。
:::


## 例子

示例: 添加一个每5分钟执行的带描述任务

```sh
x cron add --name myjob --desc "say hello" "*/5 * * * *" "echo hello"
```

示例: 添加一个只执行一次的定时任务

```sh
x cron add --once --name greeting "0 9 * * *" "echo good morning"
```

示例: 列出所有任务

```sh
x cron ls
```

示例: 删除任务

```sh
x cron rm myjob
```

示例: 测试当前时间是否匹配 cron 表达式

```sh
x cron match "*/5 * * * *"
```

示例: 测试指定时间是否匹配 cron 表达式

```sh
x cron match "*/5 * * * *" "30 8 16 4 4"
```

示例: 设置当前命名空间（DEFAULT）的调度时区

```sh
x cron tz Asia/Shanghai
```

示例: 启动 cron 守护进程

```sh
x cron service start
```

示例: 前台调试指定命名空间的守护进程

```sh
x cron run --ns mynamespace
```

示例: 手动触发一次任务补跑

```sh
x cron runonce
```

示例: 直接执行指定任务测试效果

```sh
x cron exec myjob
```

示例: 查看任务最近一次执行的详情

```sh
x cron history myjob
```

示例: 查看指定时间戳的执行详情

```sh
x cron history myjob 1715673705
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cron add](/mod/cron/add.md) | 添加一个 cron 任务 |
| [x cron rm](/mod/cron/rm.md) | 删除指定任务 |
| [x cron ls](/mod/cron/ls.md) | 列出当前命名空间下的所有任务（TSV 格式：名称 表达式 描述 一次性 上次开始 上次结束 上次状态 上次退出码 命令） |
| [x cron match](/mod/cron/match.md) | 测试指定时间是否匹配 cron 表达式（默认使用当前时间） |
| [x cron tz](/mod/cron/tz.md) | 配置任务调度时区（省略参数时查看当前配置） |
| [x cron run](/mod/cron/run.md) | 前台运行 cron 守护进程（循环执行，每分钟检查并运行匹配任务） |
| [x cron runonce](/mod/cron/runonce.md) | 立即执行当前时间匹配的所有任务（单次执行，不循环） |
| [x cron history](/mod/cron/history.md) | 查看任务的执行详情（省略时间戳时显示最近一次） |
| [x cron exec](/mod/cron/exec.md) | 直接执行指定任务的命令（忽略 cron 时间匹配，用于测试） |
| [x cron service](/mod/cron/service.md) | 管理 cron 守护进程 |
