---
url: /mod/apk.md
---
# x apk

Alpine Package Keeper (apk) 命令增强工具。

提供交互式 UI、镜像源管理、代理设置、漏洞扫描等功能。

## 例子

使用交互式 APP 搜索所有可用的软件包

```sh
x apk
```

设置 apk 镜像源为清华大学镜像源（TUNA）

```sh
x apk mirror set tuna
```

列出当前可用的镜像源

```sh
x apk mirror ls
```

使用 apk 安装 curl

```sh
x apk install curl
```

使用 OSV-Scanner 检查已安装软件包依赖项中的现有漏洞

```sh
x apk osv
```

更新可用软件包列表

```sh
x apk update
```

## 使用

```sh
x apk [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `apk` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x apk osv](/mod/apk/osv.md) | 使用 OSV-Scanner 检查已安装软件包依赖项中的现有漏洞 |
| [x apk mirror](/mod/apk/mirror.md) | 设置 apk 的镜像源 |
| [x apk proxy](/mod/apk/proxy.md) | 显示或更改 apk 当前使用的代理 |
| [x apk install](/mod/apk/install.md) | 安装软件工具（交互环境下默认使用交互式 APP） |
| [x apk fz](/mod/apk/fz.md) | 使用 fzf 作为交互式 UI 来选择需要安装的应用 |
| [x apk ls](/mod/apk/ls.md) | 列出已安装软件 |
| [x apk la](/mod/apk/la.md) | 列出可安装的软件 |
