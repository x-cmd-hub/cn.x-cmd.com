---
url: /mod/cron/service.md
---
# x cron service

管理 cron 守护进程


::: tip
守护进程意外停止？用 x cron service status 检查，service log 查看日志
:::


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | 启动 cron 守护进程 |
| [x cron service stop](#x-cron-service-stop) | 停止 cron 守护进程 |
| [x cron service restart](#x-cron-service-restart) | 重启 cron 守护进程 |
| [x cron service status](#x-cron-service-status) | 查看 cron 守护进程状态 |
| [x cron service log](#x-cron-service-log) | 查看 cron 守护进程日志 |
| [x cron service run](#x-cron-service-run) | 前台运行 cron 守护进程（输出重定向到日志） |


### x cron service start

启动 cron 守护进程


- **使用**:

```sh
x cron service start
```

### x cron service stop

停止 cron 守护进程


- **使用**:

```sh
x cron service stop
```

### x cron service restart

重启 cron 守护进程


- **使用**:

```sh
x cron service restart
```

### x cron service status

查看 cron 守护进程状态


- **使用**:

```sh
x cron service status
```

### x cron service log

查看 cron 守护进程日志


- **使用**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-n` |  | 输出最后 N 行日志 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-f` | 持续跟踪日志输出 |


### x cron service run

前台运行 cron 守护进程（输出重定向到日志）


- **使用**:

```sh
x cron service run
```