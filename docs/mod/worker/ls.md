---
url: /mod/worker/ls.md
---
# x worker ls

列出所有 Worker


::: tip 默认 TSV 输出，各列含义为：name（Worker 名称）、pid（进程 ID）、fingerprint（进程指纹）、stime（启动时间戳）、state（ongoing 运行中 / done 已结束）。
需要结构化数据可用 --json 或 --yml。
:::


## 使用

```sh
x worker ls [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空间 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tsv` | 以 TSV 格式输出 |
| `--json` | 以 JSON 格式输出 |
| `--yml` | 以 YAML 格式输出 |
