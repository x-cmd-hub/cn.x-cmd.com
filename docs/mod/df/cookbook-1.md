---
url: /mod/df/cookbook-1.md
---

# x df - 您的磁盘空间管理大师

在日常的 Linux 或 macOS 系统管理中，`df` (disk free) 命令是我们检查文件系统磁盘空间使用情况的得力助手。然而，有时我们不仅想知道空间用了多少，还想了解这些分区的挂载属性。`x df` 命令应运而生，它巧妙地结合了传统 `df` 命令和 `mount` 命令的输出，为你提供一个更全面、更易读的磁盘信息视图。

`x df` 不仅增强了信息展示，还支持多种输出格式，包括交互式的 TUI 应用、CSV 和 TSV 格式，以及原始的 `df` 输出。让我们一起探索它的强大功能吧！

## 智能的默认体验：`x df`

当你直接运行 `x df` 时，它会展现出它的"智能"一面：

:::: ul
::: li **输出接到终端 (TTY)**
会启动 TUI，便于浏览各分区：文件系统、类型、容量、用量、**挂载路径 (Mounted_path)**、**挂载属性 (Mounted_attr)** 等。
:::
::: li **输出被重定向或接到管道**
默认以 TSV 输出，适合脚本或后续文本处理。
:::
::::

```sh
x df
```

这个命令的核心优势在于，它不仅仅是 `df` 的简单封装。它会额外执行 `mount` 命令，解析其输出，并将每个分区的挂载选项（如 `rw`, `noatime`, `nodiratime` 等）清晰地附加到结果中，让你对分区的特性一目了然。

![df.1_1](/image/mod/df.1_1.webp)

::: tip
**表头说明:**
不同的操作系统上，`x df` 输出的表头会略有差异，以适应各自 `df` 命令的特性：

- **Linux / Windows：** `Filesystem, Type, Size, Used, Avail, Use%, Mounted_path, Mounted_attr`
- **macOS：** `Filesystem, Type, Size, Used, Avail, Capacity, iused, ifree, %iused, Mounted_path, Mounted_attr`
:::

## CSV 格式输出：`x df --csv`

对于需要将磁盘信息导入电子表格（如 Excel, Google Sheets, LibreOffice Calc）或用作其他数据处理程序输入的用户，CSV (Comma-Separated Values) 格式无疑是最佳选择。

使用 `x df --csv` 命令，你可以轻松获取逗号分隔的磁盘分区信息。每一行代表一个分区，字段间用逗号隔开，并且包含由 `mount` 命令提供的额外挂载属性。

```sh
x df --csv
```

![df.1_2](/image/mod/df.1_2.webp)

这使得数据分析和报告制作变得异常简单。

## TSV 格式输出：`x df --tsv`

TSV (Tab-Separated Values) 格式是另一种流行的纯文本数据交换格式，尤其在命令行工具和脚本中非常受欢迎，因为它通常能更好地处理包含逗号的字段值。

`x df --tsv` 命令会输出以制表符分隔的磁盘信息。如前所述，这也是 `x df` 在非终端输出时的默认格式。

```sh
x df --tsv
```

![df.1_3](/image/mod/df.1_3.webp)

这种格式非常适合用 `awk`, `cut`, `sort` 等标准 Unix 工具进行后续处理。

## 原始数据输出：`x df --raw`

有时，你可能需要获取系统 `df` 命令最原始的输出，但又希望它能有一些基础的整理，比如按文件系统名称排序。`x df --raw` 选项就是为此设计的。

它会执行系统自带的 `df` 命令（在 Linux 上通常是 `df -aTh`，在 macOS 上是 `df -aYkh`，除非使用了 `--numeric` 选项），然后对其输出进行排序（表头行除外）。

```sh
x df --raw
```

![df.1_4](/image/mod/df.1_4.webp)

这个选项为你提供了一个干净、排序过的基础 `df` 输出，方便你进行自定义的分析或只是快速查看原始数据。

---

`x df` 通过整合 `df` 和 `mount` 的信息，并提供灵活的输出选项，极大地增强了我们查看和管理磁盘空间的能力。无论是交互式探索、脚本自动化处理，还是数据导入分析，`x df` 都能提供便捷高效的解决方案。不妨现在就试试看，体验它带来的便利吧！
