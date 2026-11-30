---
url: /mod/umami/session.md
---
# x umami session

会话相关操作

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x umami session stat](#x-umami-session-stat) | 获取网站会话统计（访客数、会话数等） |


### x umami session stat

获取网站会话统计（访客数、会话数等）


- **例子**:

获取会话统计（默认交互表格）

```sh
x umami session stat x-cmd
```

以 JSON 格式获取会话统计

```sh
x umami session stat x-cmd --json
```

指定时间范围获取会话统计

```sh
x umami session stat x-cmd --startAt 0 --endAt 9999999999999
```

按国家筛选会话统计

```sh
x umami session stat x-cmd --country CN
```

按操作系统筛选会话统计

```sh
x umami session stat x-cmd --os linux
```

按浏览器筛选会话统计

```sh
x umami session stat x-cmd --browser chrome
```

按设备类型筛选会话统计

```sh
x umami session stat x-cmd --device mobile
```

按 URL 筛选会话统计

```sh
x umami session stat x-cmd --url /page
```

按来源筛选会话统计

```sh
x umami session stat x-cmd --referrer google.com
```

- **使用**:

```sh
x umami session stat <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |
