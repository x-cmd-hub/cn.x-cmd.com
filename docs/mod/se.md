---
url: /mod/se.md
---
# x se

搜索和浏览 Stack Exchange

## 例子

示例: 搜索 'how to use jq' 相关问题

```sh
x se search "how to use jq"
```

示例: 在 Ask Ubuntu 站点搜索 bash 相关问题

```sh
x se :au "bash loop"
```

示例: 在 Stack Overflow 搜索 python json 问题

```sh
x se :so "python json"
```

示例: 获取 ID 为 75261408 的问题答案

```sh
x se question 75261408
```

示例: 交互式查看问题答案列表

```sh
x se question --app 75261408
```

示例: 获取问题的所有答案

```sh
x se question --showall 75261408
```

示例: 获取指定 ID 的答案内容

```sh
x se answer 75261409
```

示例: 列出所有支持的站点

```sh
x se site ls
```

示例: 查看 stackoverflow 站点域名

```sh
x se site domain stackoverflow
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x se search](/mod/se/search.md) | 搜索符合条件的问题 |
| [x se question](/mod/se/question.md) | 获取问题的答案 |
| [x se answer](/mod/se/answer.md) | 获取指定的答案 |
| [x se site](/mod/se/site.md) | 查看网站列表 |
| [x se ddgo](/mod/se/ddgo.md) | 使用 DuckDuckGo 在 Stack Exchange 中搜索相关信息 |
