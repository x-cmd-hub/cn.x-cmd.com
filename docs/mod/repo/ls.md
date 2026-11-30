---
url: /mod/repo/ls.md
---
# x repo ls

列出所有已克隆的代码仓库

## 使用

```sh
x repo ls [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--raw` | 原始路径输出（provider/org/repo） |
| `--tsv` | TSV 表格格式输出（provider, owner, name, filepath） |
| `--csv` | CSV 表格格式输出 |
| `--app` | 交互式 csv app 浏览 |
| `--auto` | 自动模式（TTY→app, 管道→tsv） |
