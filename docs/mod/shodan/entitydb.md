---
url: /mod/shodan/entitydb.md
---
# x shodan entitydb

查询美国上市企业的信息

## 例子

列出美国上市企业

```sh
x shodan entitydb ls
```

网络数据库中搜索 谷歌公司的信息

```sh
x shodan entitydb search GOOGL
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | 列出美国上市企业 |
| [x shodan entitydb search](#x-shodan-entitydb-search) | 搜索美国上市企业 |


### x shodan entitydb ls

列出美国上市企业


- **使用**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

搜索美国上市企业


- **使用**:

```sh
x shodan entitydb search <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 提供一个企业的名字 或者 一个ID |
