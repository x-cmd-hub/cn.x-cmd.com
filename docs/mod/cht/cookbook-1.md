---
url: /mod/cht/cookbook-1.md
---

# x cht - 开发者的命令行速查表

## 简介

`x cht` 模块是一个强大的命令行工具，它能帮助开发者快速查找各种命令和编程语言的速查表（cheat sheets）。该模块的数据来源是 [cheat.sh](https://cht.sh/)，一个由社区维护的、包含大量编程语言、数据库系统和 Unix/Linux 命令的知识库。  `x cht` 提供简洁明了的示例，方便开发者快速上手和查找特定功能，就像随身携带的"小抄"。

::: tip
相较于冗长的帮助文档，`x cht` 提供更精简、更易于理解的使用示例，让你能够快速掌握命令的用法。它与 `x tldr` 和传统的帮助文档互为补充：
- `x tldr`：提供最常用的简短示例
- 帮助文档：提供详尽的解释
- `x cht`：涵盖命令的各种功能和用法
:::


## 主要功能

`x cht` 提供以下几种主要功能：

:::: ul

::: li **直接查速查表**
执行 `x cht <command|language>` 获取某命令或语言的速查表，例如 `x cht ls`、`x cht python`。
:::

::: li **关键词搜索**
`x cht -s <keyword>` 按关键词检索；支持忽略大小写、递归、词边界等。例如 `x cht -s python`、`x cht -s -r regex`。
:::

::: li **特定类型速查表**
还可使用：

- `x cht :learn <language>`：初学者向 `learn-x-in-minutes` 风格
- `x cht :1line <language>`：一行代码合集
- `x cht :weirdness <language>`：偏门或有趣示例

:::

::::

## 使用示例

以下是一些 `x cht` 的使用示例：

::::ul

::: li 获取 `ls` 命令的速查表:

```bash
x cht ls
```
:::

::: li 获取 Python 语言的速查表:

```bash
x cht python
```
:::

::: li 搜索包含 "regex" 关键词的速查表 (不区分大小写，递归搜索):

```bash
x cht -s -i -r regex
```
:::

::: li 获取适合初学者学习 Python 的速查表:

```bash
x cht :learn python
```
:::

::: li 获取 Python 语言的一行代码集合:

```bash
x cht :1line python
```
:::

::: li 列出所有可用的速查表:

```bash
x cht -l
```
:::

::: li 查看 `x cht` 的帮助信息:

```bash
x cht -h  # 或 x cht --help 或 x cht :h
```
:::

::::


## 总结

`x cht` 是一个高效便捷的命令行工具，它能帮助开发者快速查找各种命令和编程语言的速查表，极大地提高开发效率。 通过简洁的命令和强大的搜索功能，`x cht` 成为你开发过程中的得力助手。  建议结合 `x tldr` 和帮助文档一起使用，以获得更全面的信息。
