---
url: /mod/worker/stop.md
---
# x worker stop

关闭指定 Worker 进程并清理状态文件


::: tip
进程卡住不退？调大 --timeout（默认 3 秒），超时后自动 SIGKILL；日志和命令文件不受影响
:::


## 使用

```sh
x worker stop [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空间 |
| `--name` |  | 指定 Worker 名称 |
| `--timeout` |  | SIGTERM 等待超时秒数 |
