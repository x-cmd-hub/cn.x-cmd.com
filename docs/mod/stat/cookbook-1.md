---
url: /mod/stat/cookbook-1.md
---

# x stat - 增强型文件信息查看工具

`x stat` 命令是对标准 `stat` 命令的增强，它提供更丰富的功能，包括多种输出格式 (JSON, CSV, TSV) 和交互式用户界面 (TUI)。  它可以帮助你更方便快捷地查看文件信息。


## 快速上手

### 查看当前目录下所有文件信息

使用 `x stat` 命令即可查看当前目录下所有文件的详细信息，默认以 TUI (文本用户界面) 的方式展示：

```bash
x stat
```

**demo**

### 查看指定文件信息

要查看特定文件的信息，只需将文件名作为参数传入：

```bash
x stat testfile.txt
```

这将显示 `testfile.txt` 文件的详细信息。

### 不同的输出格式

`x stat` 支持多种输出格式，方便你将数据导入到其他工具或程序中：

::::ul
:::li JSON 格式
使用 `-j` 或 `--json` 选项输出 JSON 格式的数据
```bash
x stat -j
```
:::

:::li CSV 格式
使用 `-c` 或 `--csv` 选项输出 CSV 格式的数据
```bash
x stat -c
```
:::

:::li TSV 格式
使用 `-t` 或 `--tsv` 选项输出 TSV 格式的数据
```bash
x stat -t
```
:::
::::

### 交互式用户界面 (TUI)

`x stat` 默认使用 TUI 显示文件信息，提供更直观的查看体验。  你可以使用方向键和空格键来浏览文件信息。  如果你想强制使用 TUI，可以使用 `--app` 选项：

```bash
x stat --app
```

::: tip
x stat 支持多种输出格式，满足不同场景需求
:::

## 更多信息

请访问我们的主页了解更多信息：[https://x-cmd.com/mod/stat](https://x-cmd.com/mod/stat)
