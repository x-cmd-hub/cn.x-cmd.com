---
url: /mod/ossinsight/trend.md
---
# x ossinsight trend

获取热门仓库趋势

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ossinsight trend ls](#x-ossinsight-trend-ls) | 列出热门仓库 |


### x ossinsight trend ls

列出热门仓库


- **例子**:

列出热门仓库（默认交互表格）

```sh
x ossinsight trend ls
```

按 7 天周期查看热门

```sh
x ossinsight trend ls --period 7d
```

按 30 天周期查看热门

```sh
x ossinsight trend ls --period 30d
```

筛选 Python 语言的热门仓库

```sh
x ossinsight trend ls --language python
```

以 CSV 格式查看热门仓库

```sh
x ossinsight trend ls --csv
```

以 JSON 格式查看热门仓库

```sh
x ossinsight trend ls --json
```

查看第二页热门仓库

```sh
x ossinsight trend ls --page 2
```

- **使用**:

```sh
x ossinsight trend ls
```