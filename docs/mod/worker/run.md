---
url: /mod/worker/run.md
---
# x worker run

启动一个后台 Worker 进程


::: tip
写了一个长跑脚本不想占终端？用 --name 命名后启动，日志自动保存在 runner.$name 目录
:::


## 使用

```sh
x worker run [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空间 |
| `--name` |  | 指定 Worker 名称 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--` | 分隔选项与要执行的命令 |
