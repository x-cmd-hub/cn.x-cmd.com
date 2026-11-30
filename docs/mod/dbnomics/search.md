---
url: /mod/dbnomics/search.md
---
# x dbnomics search

全文搜索数据集


::: tip
search 结果通常不够精确，建议优先用 provider → dataset → series 路径查找数据。
:::


## 例子

示例: 搜索 GDP France

```sh
x dbnomics search "GDP France"
```

示例: JSON 格式输出搜索结果，适合程序处理

```sh
x dbnomics search --json "unemployment"
```

## 使用

```sh
x dbnomics search [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 搜索关键词 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--limit` | 返回项目数量 (最大 100) |
| `--offset` | 跳过的项目数量 |
