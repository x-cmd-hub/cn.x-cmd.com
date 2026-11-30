---
url: /mod/shodan/cpe.md
---
# x shodan cpe

检索基于指定产品的 CPE 2.3 字典

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | 检索基于指定产品的 CPE 2.3 字典 |
| [x shodan cpe count](#x-shodan-cpe-count) | 查看符合条件的条目个数 |


### x shodan cpe search

检索基于指定产品的 CPE 2.3 字典


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | 用于 CVE 信息检索的产品名称 |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | 结果集中要跳过的 CVE 数。（默认值为 0） |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | 单个查询中要返回的最大 CVE 数（默认值为 1000） |


### x shodan cpe search --product

用于 CVE 信息检索的产品名称


- **使用**:

```sh
x shodan cpe search --product <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 产品名称 |


### x shodan cpe search --skip

结果集中要跳过的 CVE 数。（默认值为 0）


- **使用**:

```sh
x shodan cpe search --skip <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 数字 |


### x shodan cpe search --limit

单个查询中要返回的最大 CVE 数（默认值为 1000）


- **使用**:

```sh
x shodan cpe search --limit <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 数字 |


### x shodan cpe count

查看符合条件的条目个数


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | 用于 CVE 信息检索的产品名称 |


### x shodan cpe count --product

用于 CVE 信息检索的产品名称


- **使用**:

```sh
x shodan cpe count --product <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 产品名称 |
