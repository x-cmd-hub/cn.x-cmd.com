---
url: /mod/arp/cookbook-1.md
---

# x arp - 获取 ARP 缓存表信息

`x arp` 模块用于显示本地系统的 ARP 缓存表信息。它支持多种输出格式，包括交互式 TUI 应用、CSV 和 TSV 格式，方便用户以不同方式查看和分析 ARP 表数据。

## 快速上手

最简单的使用方法是直接运行 `x arp` 命令：

```bash
x arp
```

::: tip
此命令等同于 `x arp --auto`。系统会根据标准输出是否连接到终端 (tty) 自动选择输出模式：连接到终端则启动交互式 TUI 应用 (`--app`)；否则以 TSV 格式 (`--tsv`) 输出。
:::

## 输出格式选项

`x arp` 提供多种输出格式选项，满足不同需求：

:::: ul
::: li **`--app`（交互式 TUI）**
在终端下以 TUI 展示 ARP 表，便于浏览与筛选；stdout 接到终端时一般为默认行为。
:::
::: li **`--tsv` / `-t`**
TSV 输出，便于导入表格或脚本处理。表头：`ip, mac, if, suspicious, scope, type, vendor`。
:::
::: li **`--csv` / `-c`**
CSV 输出，语义与 TSV 类似，仅分隔符不同。
:::
::: li **`--raw` / `-r`**
按原始格式输出 ARP 数据。
:::
::::

## 高级选项

除了基本的输出格式选项外，`x arp` 还提供一些高级选项：

:::: ul
::: li **`--all` / `-a`**
列出全部表项（含 MAC 为 `incomplete` 的项）；默认有时只显示完整项。
:::
::: li **`--no-vendor` / `-n`**
不解析/展示厂商字段，输出更短、更快。
:::
::::

## 示例

以下是一些 `x arp` 命令的示例：

:::: ul
::: li **以交互式 TUI 应用查看 ARP 表**

```bash
x arp --app
```
:::
::: li **以 TSV 格式输出 ARP 表**

```bash
x arp --tsv
```
:::
::: li **以 CSV 格式输出 ARP 表，并显示所有条目**

```bash
x arp --csv --all
```
:::
::: li **以原始数据格式输出 ARP 表，不显示厂商信息**

```bash
x arp --raw --no-vendor
```
:::
::::

## 更多信息

欢迎访问 [https://x-cmd.com/mod/arp](https://x-cmd.com/mod/arp) 获取更多信息。
