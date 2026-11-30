---
url: /mod/dbnomics/alias.md
---
# x dbnomics alias

查看预置指标别名映射表

## 例子

示例: 列出所有预置别名

```sh
x dbnomics alias
```

示例: 搜索 CPI 相关别名

```sh
x dbnomics alias cpi
```

示例: CSV 格式输出，适合表格软件或脚本处理

```sh
x dbnomics alias --csv
```

## 使用

```sh
x dbnomics alias [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 搜索关键词（可选） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--csv` | CSV 格式输出 |
| `--tsv` | TSV 格式输出 |
| `--json` | JSON 格式输出 |
