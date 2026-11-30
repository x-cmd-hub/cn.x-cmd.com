---
url: /mod/dbnomics/dataset.md
---
# x dbnomics dataset

查询数据集

## 例子

示例: 列出 ECB 的所有数据集

```sh
x dbnomics dataset ECB
```

示例: 限制返回 20 个数据集

```sh
x dbnomics dataset --limit 20 ECB
```

示例: 获取 ECB/CIS 数据集详情

```sh
x dbnomics dataset ECB CIS
```

## 使用

```sh
x dbnomics dataset [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 提供者代码 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--limit` | 返回项目数量 |
| `--offset` | 跳过的项目数量 |
