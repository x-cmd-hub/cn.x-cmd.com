---
url: /mod/install/--available-tool.md
---
# x install --available-tool

查询当前系统支持的包管理器

## 例子

列出所有支持的包管理器（含未安装的）

```sh
x install --available-tool
```

仅列出已安装的包管理器

```sh
x install --available-tool --installed
```

## 使用

```sh
x install --available-tool [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--installed` | 仅显示已安装的包管理器 |
| `--printname` | 仅打印工具名称 |
| `--tsv` | 以 TSV 格式输出 |
| `--csv` | 以 CSV 格式输出 |
| `--app` | 使用交互式 app 查看 |
