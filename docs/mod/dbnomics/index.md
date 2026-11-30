---
url: /mod/dbnomics/index.md
---
# x dbnomics index

生成和查询本地数据集索引

## 例子

示例: 从远程下载完整数据集索引

```sh
x dbnomics index generate
```

示例: 列出所有已索引的数据集

```sh
x dbnomics index ls
```

示例: 搜索含 GDP 的数据集

```sh
x dbnomics index ls GDP
```

示例: 用 grep 过滤 Eurostat 数据集

```sh
x dbnomics index ls | grep Eurostat | head -20
```

## 使用

```sh
x dbnomics index
```