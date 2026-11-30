---
url: /mod/umami/event.md
---
# x umami event

获取 event 数据

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | 获取给定时间范围内的网站事件和字段关键记录计数 |
| [x umami event field](#x-umami-event-field) | 获取给定时间范围内的网站字段键和值记录计数 |
| [x umami event stat](#x-umami-event-stat) | 获取给定时间范围内汇总的网站事件、字段和记录 |


### x umami event ls

获取给定时间范围内的网站事件和字段关键记录计数


- **例子**:

获取事件列表（默认交互表格）

```sh
x umami event ls x-cmd
```

以 CSV 格式获取事件

```sh
x umami event ls x-cmd --csv
```

以 JSON 格式获取事件

```sh
x umami event ls x-cmd --raw
```

指定时间范围获取事件

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

筛选特定事件

```sh
x umami event ls x-cmd --event pageview
```

- **使用**:

```sh
x umami event ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |


### x umami event field

获取给定时间范围内的网站字段键和值记录计数


- **例子**:

获取事件字段统计（默认交互表格）

```sh
x umami event field x-cmd
```

以 CSV 格式获取字段统计

```sh
x umami event field x-cmd --csv
```

以 JSON 格式获取字段统计

```sh
x umami event field x-cmd --raw
```

指定时间范围获取字段统计

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **使用**:

```sh
x umami event field <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |


### x umami event stat

获取给定时间范围内汇总的网站事件、字段和记录


- **例子**:

获取事件汇总统计

```sh
x umami event stat x-cmd
```

以 JSON 格式获取汇总统计

```sh
x umami event stat x-cmd --json
```

指定时间范围获取汇总统计

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **使用**:

```sh
x umami event stat <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |
