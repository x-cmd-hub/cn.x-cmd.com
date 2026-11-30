---
url: /mod/cron/run.md
---
# x cron run

前台运行 cron 守护进程（循环执行，每分钟检查并运行匹配任务）


::: tip
调试用，前台运行可看实时输出；生产环境用 x cron service start 后台启动
:::


## 使用

```sh
x cron run [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空间（默认 DEFAULT） |
| `--fp` |  | 指定任务列表目录路径 |
