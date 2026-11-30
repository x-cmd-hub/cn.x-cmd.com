---
url: /mod/nets/view.md
---
# x nets view

显示指定表的详细信息，支持交互式选择或直接指定表名

## 例子

启动交互模式，选择要查看的表

```sh
x nets view
```

查看 internet 表（TCP/UDP 连接）的信息

```sh
x nets view internet
```

以 CSV 格式输出 route 表的信息

```sh
x nets view --tsv route
```

## 使用

```sh
x nets view|v <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要查看的表名 |
