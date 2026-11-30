---
url: /mod/htop.md
---
# x htop

htop 是系统监控工具，能够实时监控 进程、CPU、内存、磁盘和网络使用情况。

本模块是为了帮助用户在没有 htop 的环境中，使用 pixi 快速安装并使用 htop。

关于 pixi，请访问 https://prefix.dev/ 或者 'x pixi --help'。

## 例子

使用 htop 来查看进程的实时信息

```sh
x htop
```

相当于 'htop -h' 命令

```sh
x htop -- -h
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x htop --](/mod/htop/--.md) | 直接运行 htop 命令 |
