---
url: /mod/worker/info.md
---
# x worker info

显示 Worker 详细信息


::: tip
输出包含 PID、启动时间、状态（ongoing/done）；适合在脚本中判断 Worker 是否还在跑
:::


## 使用

```sh
x worker info [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空间 |
| `--name` |  | 指定 Worker 名称 |
