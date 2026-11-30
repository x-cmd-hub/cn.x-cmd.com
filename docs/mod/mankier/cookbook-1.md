---
url: /mod/mankier/cookbook-1.md
---

# x mankier - ManKier 手册页搜索和浏览工具

`x mankier` 是一个命令行工具，用于搜索和浏览 ManKier 上的手册页。ManKier 提供了大量的 Unix 命令手册页，`x mankier` 让你能够方便地访问和使用这些信息。

## 解释命令

使用 `explain` 或 `e` 命令来解释一个 shell 命令：

```bash
x mankier explain ls -l
```

这将返回 `ls -l` 命令的解释。

## 搜索手册页

使用 `query` 或 `q` 命令搜索手册页：

```bash
x mankier query grep
```

这将搜索所有包含 "grep" 的手册页。你可以使用 `-j`, `-c`, `-y` 参数分别以 JSON, CSV, YAML 格式输出结果。  `--app` 参数则会以交互式界面展示结果。

```bash
x mankier query -j grep
x mankier query -c grep
x mankier query -y grep
x mankier query --app grep
```

## 获取手册页详情

使用 `page` 命令获取指定手册页的详细信息：

```bash
x mankier page grep.1
```

这将返回 `grep` 命令的手册页内容。同样，`-j` 和 `-y` 参数可以控制输出格式。

```bash
x mankier page -j grep.1
x mankier page -y grep.1
```

## 获取手册页章节内容

使用 `section` 命令获取手册页中特定章节的内容：

```bash
x mankier section grep.1 NAME
```

这将返回 `grep` 命令手册页中 "NAME" 章节的内容。`--json` 和 `--txt` 参数控制输出格式。

## 获取手册页关联信息

使用 `ref` 命令获取所有指向和来自指定手册页的连接：

```bash
x mankier ref grep.1
```

这将返回所有与 `grep.1` 手册页相关的链接信息。`-j` 参数可以控制输出格式。

## 使用 DuckDuckGo 搜索

使用 `ddgo` 或 `:` 命令结合 DuckDuckGo 在 ManKier 网站搜索信息：

```bash
x mankier : awk
```

这将使用 DuckDuckGo 在 ManKier 网站搜索 "awk" 相关信息。

::: tip
ManKier 提供了丰富的 Unix 命令手册页，是学习 Linux/Unix 命令的绝佳资源
:::

## 更多信息

请访问 [https://x-cmd.com/mod/mankier](https://x-cmd.com/mod/mankier) 获取更多信息。
