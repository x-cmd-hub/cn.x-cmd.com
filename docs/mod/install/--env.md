---
url: /mod/install/--env.md
---
# x install --env

打印当前系统环境信息

## 例子

打印当前系统环境（平台、架构、发行版等）

```sh
x install --env
```

以 JSON 格式输出系统环境信息

```sh
x install --env --json
```

## 使用

```sh
x install --env [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出（供 AI Agent 使用） |
| `--tsv` | 以 TSV 格式输出 |
| `--csv` | 以 CSV 格式输出 |
