---
url: /mod/skill/ls.md
---
# x skill ls

列出当前项目已激活的 skills


::: tip 不指定 --skill-dir 时，扫描所有 agent（claude、codex、gemini 及通用）
的项目目录和全局目录。使用 --agent 限定范围。
:::


## 使用

```sh
x skill ls [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--agent` |  | 指定 AI Agent 类型 |
| `--skill-dir` |  | 指定 skills 存放目录 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--id` | 仅输出 skill ID 列表 |
| `--fzapp` | 使用 FZF 交互式浏览和管理 |
| `--preview` | 以人类可读格式显示 |
| `--tsv` | 以 TSV 格式输出 |
| `--csv` | 以 CSV 格式输出 |
