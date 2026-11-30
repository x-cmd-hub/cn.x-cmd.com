---
url: /mod/ncdu.md
---
# x ncdu

ncdu（NCurses Disk Usage）是一个磁盘使用量分析器。

本模块优先使用本地 ncdu 命令；若无，将通过 pkg 下载并运行，无需安装，不影响环境和系统依赖。

## 例子

使用 ncdu 来查看当前目录的磁盘使用量

```sh
x ncdu
```

相当于 'ncdu -h' 命令

```sh
x ncdu -- -h
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ncdu --](/mod/ncdu/--.md) | 直接运行 ncdu 命令 |
