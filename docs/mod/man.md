---
url: /mod/man.md
---
# x man

增强版 man 命令，交互式浏览和搜索 man 文档，并提供 tldr 快速参考与命令行解释

## 例子

示例: 使用 fzf 交互式浏览所有 man 文档

```sh
x man
```

示例: 查看 ssh 命令的 man 文档

```sh
x man ssh
```

示例: 查看 ssh 的 tldr 快速参考文档

```sh
x man :ssh
```

示例: 搜索包含 'disk' 关键字的 man 文档

```sh
x man -k disk
```

示例: 使用 fzf 列出并选择 man 文档

```sh
x man --fzf
```

示例: 使用 mankier 解释 tar 命令选项

```sh
x man --explain "tar -czvf"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x man -k](/mod/man/-k.md) | 在 man 文档中查找关键字 |
| [x man --explain](/mod/man/--explain.md) | 使用 mankier 解释命令 |
| [x man --fzf](/mod/man/--fzf.md) | 使用 fzf 列出当前系统上所有的 man 文档 |
