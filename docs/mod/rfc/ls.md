---
url: /mod/rfc/ls.md
---
# x rfc ls

列出 RFC 所有的文档


::: tip
管道筛选 RFC:输出默认 TSV,直接 grep/awk/jq 处理
:::

::: tip
做数据分析或导入 Excel/pandas:加 --csv 拿 CSV
:::

::: tip
tty 下想交互浏览:省略 flag,默认就是交互式 TUI
:::


## 例子

输出 CSV 导入 Excel/pandas

```sh
x rfc ls --csv
```

tty 下启动交互式 TUI 浏览

```sh
x rfc ls --app
```

## 使用

```sh
x rfc ls [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--csv` | 输出 CSV (适合表格软件或 pandas 导入) |
| `--tsv` | 输出 TSV —— 管道默认格式,显式指定用 |
| `--app` | 启动交互式 TUI (tty 时默认) |
