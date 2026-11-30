---
url: /mod/pacman.md
---
# x pacman

增强 pacman 命令行体验，提供交互式 UI、镜像源管理和代理配置功能

## 例子

使用交互式 APP 搜索和安装软件工具

```sh
x pacman
```

安装 fzf

```sh
x pacman install fzf
```

更新本地数据并升级系统

```sh
x pacman -Syu
```

查看原生 pacman 命令的帮助

```sh
x pacman -- -h
```

## 使用

```sh
x pacman [FLAGS] [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `pacman` 子命令或参数选项 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--runmain`, `--` | 直接运行 pacman 命令 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pacman install](/mod/pacman/install.md) | 安装软件工具（交互环境下默认使用交互式 APP） |
| [x pacman browse](/mod/pacman/browse.md) | 用浏览器打开 pacman 的 Wiki |
| [x pacman ls](/mod/pacman/ls.md) | 列出已安装软件 |
| [x pacman la](/mod/pacman/la.md) | 列出可安装的软件 |
| [x pacman proxy](/mod/pacman/proxy.md) | 显示或更改 pacman 当前使用的代理 |
| [x pacman mirror](/mod/pacman/mirror.md) | 显示或更改 pacman 当前使用的镜像 |
