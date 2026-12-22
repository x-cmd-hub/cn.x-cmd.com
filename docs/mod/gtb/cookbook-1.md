---
url: /mod/gtb/cookbook-1.md
---

# x gtb - Project Gutenberg 电子书搜索与浏览

`x gtb` 模块提供了一个方便的命令行界面，用于搜索和浏览 Project Gutenberg 上的电子书。Project Gutenberg 是一个大型的数字图书馆，包含大量的公共领域书籍。

## 搜索书籍

你可以使用 `search` 或 `s` 命令来搜索符合特定条件的书籍。

```bash
x gtb search [关键词]
```

例如，搜索包含 "Dumas" 的书籍：

```bash
x gtb search Dumas
```

你可以使用 `--csv` 参数以 CSV 格式输出结果，或者使用 `--app` 参数以交互式 UI 查看结果：

```bash
x gtb search --csv Dumas  # CSV 格式输出
x gtb search --app Dumas  # 交互式 UI 查看
```

## 查看书籍元数据

`meta` 命令可以查看书籍数据的存储位置以及列出所有书籍：

```bash
x gtb meta
```

你可以使用 `which` 子命令查看书籍数据的存储位置：

```bash
x gtb meta which
```

类似地，`ls` 子命令列出所有书籍，并支持 `--csv` 和 `--app` 参数：

```bash
x gtb meta ls  # 列出所有书籍
x gtb meta ls --csv # CSV 格式输出
x gtb meta ls --app # 交互式 UI 查看
```

## 使用 DuckDuckGo 搜索

`x gtb : [关键词]` 命令使用 DuckDuckGo 在 Project Gutenberg 网站上搜索相关信息：

```bash
x gtb : dumas  # 在 DuckDuckGo 上搜索 "dumas"
```

## 获取书籍文本内容

`txt` 命令可以获取指定书籍的原文本内容：

```bash
x gtb txt [书籍ID]
```

例如，获取 ID 为 100 的书籍文本内容：

```bash
x gtb txt 100
```

## 交互式浏览书籍

`show` 命令允许你以交互方式浏览书籍内容：

```bash
x gtb show [书籍ID]
```

例如，交互式浏览 ID 为 100 的书籍：

```bash
x gtb show 100
```

## 使用浏览器打开书籍

`open` 命令使用默认浏览器打开书籍，支持 EPUB、文本和元数据三种格式：

```bash
x gtb open [书籍ID] [--pub|--txt|--meta]
```

例如，使用默认浏览器打开 ID 为 100 的书籍的 EPUB 版本：

```bash
x gtb open 100 --pub
```

## 快速上手

以下是一些常用的 `x gtb` 命令示例：

::::ul
:::li `x gtb`
列出所有书籍
:::

:::li `x gtb search Dumas`
搜索包含 "Dumas" 的书籍
:::

:::li `x gtb : dumas`
使用 DuckDuckGo 搜索 "dumas"
:::

:::li `x gtb show 100`
获取 ID 为 100 的书籍的详细信息
:::
::::

::: tip
更多命令用法请参考官方文档
:::

更多信息，请访问 [https://x-cmd.com](https://x-cmd.com)
