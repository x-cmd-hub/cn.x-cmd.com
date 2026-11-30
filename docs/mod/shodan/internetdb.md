---
url: /mod/shodan/internetdb.md
---
# x shodan internetdb

在 shodan 的网络数据库中查找给定的 IP 信息

## 例子

先获得当前主机对外 IP，再查找该 IP 的信息

```sh
x shodan idb
```

查找 关于 8.8.8.8 的信息

```sh
x shodan idb 8.8.8.8
```

## 使用

```sh
x shodan internetdb|idb <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 提供一个 IP。如果未提供 IP，则程序将自动使用 'x shodan ip' 获取当前主机的对外 IP，并进行查询。 |
