---
url: /mod/df.md
---
# x df

增强版 `df` 命令，结合 `df` 和 `mount` 输出。

支持多种输出格式：TUI 应用、CSV、TSV 和原始格式。



平台特定列：
- Linux/Windows: 文件系统、类型、大小、已用、可用、使用率、挂载路径、挂载属性
- macOS: 文件系统、类型、大小、已用、可用、容量、已用 inode、空闲 inode、inode 使用率、挂载路径、挂载属性


::: tip 默认行为（--auto）：
- TTY 环境：启动交互式 TUI
- 管道输出：TSV 格式
:::


## 例子

交互式查看磁盘使用（TTY）或 TSV 输出（管道）

```sh
x df
```

以 TUI 应用方式查看磁盘空间

```sh
x df --app
```

CSV 格式输出磁盘信息

```sh
x df --csv
```

TSV 格式输出磁盘信息

```sh
x df --tsv
```

以纯数字形式显示磁盘大小（无单位转换）

```sh
x df --numeric
```

## 使用

```sh
x df
```