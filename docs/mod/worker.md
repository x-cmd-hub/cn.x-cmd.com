---
url: /mod/worker.md
---
# x worker

后台 Worker 进程管理模块，支持启动、停止、查询、存活检查、列表查看。

通过命名空间和名称隔离不同 Worker，使用进程指纹验证存活状态。


::: tip 三者分工：worker 是常驻后台进程管理（如守护服务）；bgjob 是一次性后台任务（run and finish）；cron 是循环定时任务调度。
完整对比参见 x bgjob --help。
:::


## 例子

示例: 启动一个名为 mytask 的后台 Worker

```sh
x worker run --name mytask -- my_command arg1
```

示例: 关闭名为 mytask 的后台 Worker

```sh
x worker stop --name mytask
```

示例: 检查 Worker 是否存活

```sh
x worker isalive --name mytask
```

示例: 查看 Worker 信息（PID、启动时间、状态）

```sh
x worker info --name mytask
```

示例: 列出所有 Worker

```sh
x worker ls
```

示例: 在自定义命名空间中启动 Worker

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x worker run](/mod/worker/run.md) | 启动一个后台 Worker 进程 |
| [x worker stop](/mod/worker/stop.md) | 关闭指定 Worker 进程并清理状态文件 |
| [x worker isalive](/mod/worker/isalive.md) | 检查指定 Worker 进程是否仍在运行 |
| [x worker info](/mod/worker/info.md) | 显示 Worker 详细信息 |
| [x worker ls](/mod/worker/ls.md) | 列出所有 Worker |
