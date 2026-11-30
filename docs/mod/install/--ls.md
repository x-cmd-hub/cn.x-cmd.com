---
url: /mod/install/--ls.md
---
# x install --ls

列出 install 模块收录的所有软件

## 例子

列出所有支持的软件（终端下启用交互 UI）

```sh
x install --ls
```

以 TSV 格式输出所有软件索引

```sh
x install --ls --tsv
```

## 使用

```sh
x install --ls [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tsv` | 以 TSV 格式输出完整的软件索引 |
| `--csv` | 以 CSV 格式输出完整的软件索引 |
