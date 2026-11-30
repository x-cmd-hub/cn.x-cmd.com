---
url: /mod/shodan/dns.md
---
# x shodan dns

DNS 查看

## 例子

获取 shodan.io 的所有子域和其他DNS条目。

```sh
x shodan dns domain shodan.io
```

查找IP地址为  8.8.8.8 的列表定义的主机名

```sh
x shodan dns rev 8.8.8.8
```

查找提供的主机名为 google.com 和 facebook.com 的IP地址

```sh
x shodan dns res google.com facebook.com
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan dns domain](#x-shodan-dns-domain) | 获取给定域名的所有子域和其他DNS条目。每次查询消耗1个查询信用 |
| [x shodan dns resolve](#x-shodan-dns-resolve) | 查找提供的主机名列表的IP地址 |
| [x shodan dns reverse](#x-shodan-dns-reverse) | 查找已为给定的IP地址列表定义的主机名 |


### x shodan dns domain

获取给定域名的所有子域和其他DNS条目。每次查询消耗1个查询信用


- **使用**:

```sh
x shodan dns domain|d <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 提供一个域名 |


### x shodan dns resolve

查找提供的主机名列表的IP地址


- **使用**:

```sh
x shodan dns resolve|res <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 提供一个或多个域名 ( ex. google.com facebook.com) |


### x shodan dns reverse

查找已为给定的IP地址列表定义的主机名


- **使用**:

```sh
x shodan dns reverse|rev <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 提供一个或多个 IP ( ex. 8.8.8.8 1.1.1.1 ) |
