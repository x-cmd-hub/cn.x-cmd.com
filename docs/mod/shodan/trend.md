---
url: /mod/shodan/trend.md
---
# x shodan trend

查看 Shodan 历史结果的逐月分析

## 例子

列出可在搜索查询中使用的过滤器列表

```sh
x shodan trend filter
```

列出可用于获取属性的顶级值分布的维度列表

```sh
x shodan trend facets
```

获取检索条件是 22 端口的每个月的搜索次数

```sh
x shodan trend search port:22
```

使用 Shodan 趋势搜索，搜索在特定国家使用 Nginx 产品的情况

```sh
x shodan trend search -- product:nginx country
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | 查看 Shodan 历史结果的逐月分析 |


### x shodan trend search

查看 Shodan 历史结果的逐月分析


- **使用**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--` |  |  |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | 列出可在搜索查询中使用的过滤器列表。 |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | 列出可用于获取属性的顶级值分布的维度列表。 |


### x shodan trend search filter

列出可在搜索查询中使用的过滤器列表。


- **使用**:

```sh
x shodan trend search filter [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |


### x shodan trend search facets

列出可用于获取属性的顶级值分布的维度列表。


- **使用**:

```sh
x shodan trend search facets [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |
