---
url: /mod/dbnomics/series.md
---
# x dbnomics series

查询时间序列

## 例子

示例: 列出 ECB/CIS 数据集的所有序列

```sh
x dbnomics series ECB CIS
```

示例: 包含观测值

```sh
x dbnomics series --observations ECB CIS
```

示例: 获取特定序列的观测值

```sh
x dbnomics series --observations ECB CIS A.S0.N.F_CEC_CGG_D0.F
```

## 使用

```sh
x dbnomics series [FLAGS] <#1> <#2> <#3>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 提供者代码 |
| `#2` | 数据集代码 |
| `#3` | 序列代码（可选） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--observations` | 返回观测值 |
| `--facets` | 返回维度统计 |
| `--no-metadata` | 不返回元数据 |
| `--format` | 输出格式 (json, csv) |
| `--align-periods` | 对齐所有时间序列的周期 |
| `--dimensions` | JSON 维度过滤对象 |
| `--q` | 全文搜索查询 |
| `--limit` | 返回项目数量 (最大 1000) |
| `--offset` | 跳过的项目数量 |
