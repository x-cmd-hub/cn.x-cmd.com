---
url: /mod/mankier.md
---
# x mankier

通过 ManKier API 实现的搜索和浏览 ManKier 手册页的命令行客户端工具，关于 ManKier，请访问 https://www.mankier.com/about

## 例子

示例: 解释 tar 命令及其选项的含义

```sh
x mankier explain "tar -czvf"
```

示例: 解释 jq -cr 命令选项

```sh
x mankier explain jq -cr
```

示例: 搜索以 'ls' 开头的手册页

```sh
x mankier query ls
```

示例: 使用交互式 UI 搜索 regex 相关手册

```sh
x mankier query --app regex
```

示例: 获取 jq.1 的详细手册页内容

```sh
x mankier page jq.1
```

示例: 使用 DDGo 在 ManKier 网站搜索 nvme

```sh
x mankier : nvme
```

示例: 获取 tar 手册 NAME 部分的内容

```sh
x mankier section NAME tar
```

示例: 获取 tar 手册的所有相关链接

```sh
x mankier ref tar
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mankier explain](/mod/mankier/explain.md) | 解释 shell 命令 |
| [x mankier query](/mod/mankier/query.md) | 搜索手册页 |
| [x mankier page](/mod/mankier/page.md) | 获取指定手册页的详细信息 |
| [x mankier section](/mod/mankier/section.md) | 获取手册页中指定部分的内容 |
| [x mankier ref](/mod/mankier/ref.md) | 获取所有指向和来自手册页的连接 |
| [x mankier ddgo](/mod/mankier/ddgo.md) | 使用 DuckDuckGo 在 ManKier 网站搜索相关信息 |
