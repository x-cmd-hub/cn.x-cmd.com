---
url: /mod/nets.md
---
# x nets

nets 是一个为 netstat 命令设计的增强模块，旨在提供更直观的方式来显示网络统计信息。

它支持交互式模式、多种输出格式以及灵活的过滤功能，极大地简化了网络状态的查看和分析。

## 例子

启动交互模式，选择要查看的表，等同于 'x nets view'

```sh
x nets
```

更新所有表的数据

```sh
x nets update
```

查看 internet 表（TCP/UDP 连接）的信息

```sh
x nets view internet
```

以 CSV 格式输出 route 表的信息

```sh
x nets view --tsv route
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x nets view](/mod/nets/view.md) | 显示指定表的详细信息，支持交互式选择或直接指定表名 |
| [x nets update](/mod/nets/update.md) | 更新所有表的数据 |
| [x nets ls](/mod/nets/ls.md) | 列出所有可用的表 |
