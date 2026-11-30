---
url: /mod/column.md
---
# x column

GNU `column` 的 awk 重新实现，100% 兼容 — 把分隔文本对齐成表格，或把多行输入排成多列；TTY 自动给标题行反色，table 模式支持每列独立配色 + 每 N 行下划线


::: tip
直接当 `column` 用：`x column -t -s : file` 就是 GNU `column -t -s : file`，选项在前
:::

::: tip
`--tsv` 是 `-t -s $'\t'` 的简写；`--csv` 是先 `x tsv fromcsv` 转 TSV 再 `-t -s $'\t'`，自动处理引号包裹的字段
:::

::: tip
默认分隔符是空白（空格 / Tab），连续空白自动合并（和 GNU column 一样）；想要保留空单元格加 -n
:::

::: tip
不带 -t 是填充模式：每行一条记录，按 -c 宽度排成多列（默认读终端宽度，80 兜底），适合 `ls | x column` 这种场景
:::

::: tip
着色是 TTY 感知的：stdout 是终端就给标题行（第 1 行）上 `\033[7m...\033[0m` 反相高亮，其余行原样，是管道就关色（保证 grep / 二次处理不带乱码）
:::

::: tip
NO_COLOR=1 关色，--color 强制开，--no-color 强制关
:::

::: tip
内部纯 shell + awk：解析在 shell 里做，对齐/反色逻辑在 lib/awk/table.awk 和 lib/awk/fill.awk 里
:::

::: tip
适用于无 column 的环境（busybox 容器、Alpine 镜像、最小化 rootfs）：只要有 dash + awk 就能跑，零额外依赖
:::


## 例子

示例: 表格化 /etc/passwd 的 TSV 输出

```sh
x passwd --tsv | x column --tsv
```

示例: 表格化 epoch river 输出（pipe 时自动 TSV）

```sh
x epoch river | x column --tsv
```

示例: 表格化 CSV 输出（--csv 内置引号包裹字段的处理）

```sh
x csv file.csv | x column --csv
```

示例: 表格化 ps 输出（默认空白分隔，连续空白自动合并）

```sh
ps -eo pid,user,comm | x column -t
```

场景: 不带 -t：把 ls 输出排成多列（按终端宽度）

```sh
ls | x column
```

场景: 强制不要颜色（遵循 NO_COLOR 约定）

```sh
NO_COLOR=1 x column -t -s : file
```

场景: 强制带颜色输出，pipe 给 less -R 翻看

```sh
x column -t -s : --color file | less -R
```

## 使用

```sh
x column
```