---
url: /mod/cwe/ls.md
---
# x cwe ls

流式输出所有已缓存的 CWE 行。TTY 自动进入 fzf；管道输出 TSV；若缓存超过 30 天则自动刷新。

## 例子

自动：stdout 是 TTY 时进入 fzf 选择器，管道则输出原始 TSV；若缓存超过 30 天则自动刷新

```sh
x cwe ls
```

强制输出原始 TSV（适合管道至 awk/grep/fzf --filter）

```sh
x cwe ls --tsv
```

以人类可读块流式输出每条记录

```sh
x cwe ls --yml
```

以 JSON 流式输出每条记录（每行一条）

```sh
x cwe ls --json
```

以 CSV 流式输出每条记录

```sh
x cwe ls --csv
```

等宽对齐表格（含表头）

```sh
x cwe ls --table
```

强制进入 fzf 选择器（带 --yml 预览面板）

```sh
x cwe ls fz
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cwe ls fz](#x-cwe-ls-fz) | 交互式 fzf 选择器（预览面板 = 完整记录） |


### x cwe ls fz

交互式 fzf 选择器（预览面板 = 完整记录）


- **使用**:

```sh
x cwe ls fz|--fz
```