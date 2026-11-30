---
url: /mod/mosh.md
---
# x mosh

Mosh (https://mosh.org/) 是交互式 SSH 的替代品，特别适用于不稳定网络下的远程连接; 支持漫游、间歇性连接、智能回显和行编辑等功能。

本模块优先使用本地 mosh 命令，若无，将通过 pixi 下载并运行，无需安装，不影响环境和系统依赖（暂不支持 windows）。

关于 pixi，请访问 https://prefix.dev/ 或者 'x pixi --help'。

## 例子

连接到远程服务器

```sh
x mosh root@192.168.1.134
```

选择 Mosh UDP 80 端口

```sh
x mosh -p 80 root@192.168.1.134
```

使用 2222 端口连接到远程服务器

```sh
x mosh --ssh="ssh -p 2222" root@192.168.1.134
```

相当于 'mosh -h' 命令

```sh
x mosh -- -h
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mosh --](/mod/mosh/--.md) | 直接运行 mosh 命令 |
