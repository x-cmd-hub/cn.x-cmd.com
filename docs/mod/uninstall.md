---
url: /mod/uninstall.md
---
# x uninstall

在不同的操作系统中快速查询已安装的软件，并进行卸载


::: tip
目前仅支持以下包管理器：brew, scoop, apt, dnf, apk, pacman, pixi, xpkg
:::


## 例子

使用交互式 APP 列出已安装软件，并进行卸载

```sh
x uninstall
```

卸载 brew 安装的 bat

```sh
x uninstall brew bat
```

卸载 x-cmd

```sh
x uninstall self
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x uninstall ls](/mod/uninstall/ls.md) | 列出系统包管理器以及第三方包管理器安装的软件 |
| [x uninstall rm](/mod/uninstall/rm.md) | 卸载指定包管理器安装的软件 |
| [x uninstall self](/mod/uninstall/self.md) | 卸载 x-cmd |
