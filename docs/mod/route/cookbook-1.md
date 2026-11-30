---
url: /mod/route/cookbook-1.md
---

# x route - 查看路由表

`x route` 命令用于查看系统的路由表信息。它提供多种输出格式，方便用户根据需要选择合适的展示方式。

## 快速上手

最简单的使用方法是直接运行 `x route` 命令：

```bash
x route
```

这将以默认格式（通常是表格形式）显示路由表信息。

## 输出格式选项

`x route` 命令支持多种输出格式，可以通过以下选项进行指定：

::::ul
:::li `-c` 或 `--csv`
以 CSV (Comma Separated Values) 格式输出路由表。CSV 格式方便导入到电子表格软件中进行处理和分析
```bash
x route --csv
```
:::

:::li `-t` 或 `--tsv`
以 TSV (Tab Separated Values) 格式输出路由表。TSV 格式与 CSV 类似，但使用制表符作为分隔符
```bash
x route --tsv
```
:::

:::li `-r` 或 `--raw`
以原始数据形式输出路由表。这将显示路由表信息的原始数据结构，适合进行编程处理
```bash
x route --raw
```
:::
::::

## 示例

以下是一些 `x route` 命令的示例及其输出：

**默认输出 (表格形式):**

```bash
x route
```

**(假设输出结果)**

```
Destination     Gateway         Genmask         Flags Metric Ref Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    0      0   0   eth0
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0   0   eth0
10.0.0.0        10.0.0.1        255.255.0.0     UG    100    0   0   eth1
```

**CSV 输出:**

```bash
x route --csv
```

**(假设输出结果)**

```csv
Destination,Gateway,Genmask,Flags,Metric,Ref,Use,Iface
0.0.0.0,192.168.1.1,0.0.0.0,UG,0,0,0,eth0
192.168.1.0,0.0.0.0,255.255.255.0,U,0,0,0,eth0
10.0.0.0,10.0.0.1,255.255.0.0,UG,100,0,0,eth1
```

**原始数据输出:**

```bash
x route --raw
```

**(假设输出结果 -  具体格式取决于底层实现，此处仅为示例)**

```json
[
  {"Destination": "0.0.0.0", "Gateway": "192.168.1.1", ...},
  {"Destination": "192.168.1.0", "Gateway": "0.0.0.0", ...},
  ...
]
```

## 注意事项

::: tip
- 该命令依赖于操作系统提供的路由表信息获取接口。
- 输出格式的具体内容可能因操作系统而异。
:::
