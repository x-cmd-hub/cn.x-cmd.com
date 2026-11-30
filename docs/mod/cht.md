---
url: /mod/cht.md
---
# x cht

内容来源于 cheat.sh 。相较于 help 文档，该模块提供的是全面而简洁的使用示例，便于查找，类似于"小抄"。

## 例子

示例: 获取 ls 命令的速查表

```sh
x cht ls
```

示例: 获取 Python 语言的速查表

```sh
x cht python
```

示例: 获取 Python 中 hello 相关示例

```sh
x cht python/hello
```

示例: 搜索包含 'python' 关键词的速查表

```sh
x cht -s python
```

示例: 递归搜索所有速查表中的 'python'

```sh
x cht -s -r python
```

示例: 不区分大小写搜索 'PYTHON'

```sh
x cht -s -i PYTHON
```

示例: 以 '.py' 为词边界搜索

```sh
x cht -s -b .py
```

示例: 获取 Python 初学者速查表

```sh
x cht --learn python
```

示例: 获取 Python 一行代码技巧集合

```sh
x cht 1line python
```

示例: 获取 Python 语言奇特示例集合

```sh
x cht weirdness python
```

示例: 列出所有可用的速查表

```sh
x cht -l
```

示例: 显示 cheat.sh 简介和使用指南

```sh
x cht -i
```

## 使用

```sh
x cht [OPTIONS] [FLAGS] [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 命令名称、编程语言、速查表（如 python/hello） |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--1line`, `:1line`, `1line` |  | 编程语言的一行代码集合 |
| `--weirdness` |  | 编程语言中奇特示例的集合 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-h`, `--help` | 显示 cht 模块的使用帮助 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cht :intro](/mod/cht/:intro.md) | cheat.sh 简介，涵盖了最重要的使用问题 |
| [x cht :list](/mod/cht/:list.md) | 列出 cheat.sh 所有的速查表 |
| [x cht --search](/mod/cht/--search.md) | 根据关键词搜索 |
| [x cht :learn](/mod/cht/:learn.md) | 显示适合初学该语言的 learn-x-in-minutes 语言速查表 |
| [x cht :h](/mod/cht/:h.md) | 获取 cheat.sh 的使用手册 |
