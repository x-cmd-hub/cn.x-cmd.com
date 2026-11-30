---
url: /mod/apt.md
---
# x apt

Debian/Ubuntu apt 命令增强工具。

提供交互式 UI、镜像源管理、代理设置、漏洞扫描等功能。

对需要 sudo 权限的命令进行包装，确保统一使用 `x apt <subcmd>` 格式。

## 例子

使用交互式 APP 搜索所有可用的软件包

```sh
x apt
```

设置 apt 镜像源为清华大学镜像源（TUNA）

```sh
x apt mirror set tuna
```

列出当前可用的镜像源

```sh
x apt mirror ls
```

使用 apt 安装 curl

```sh
x apt install curl
```

使用 OSV-Scanner 检查已安装软件包依赖项中的现有漏洞

```sh
x apt osv
```

更新可用软件包列表

```sh
x apt update
```

## 使用

```sh
x apt [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `apt` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x apt osv](/mod/apt/osv.md) | 使用 OSV-Scanner 检查已安装软件包依赖项中的现有漏洞 |
| [x apt mirror](/mod/apt/mirror.md) | 设置 apt 的镜像源 |
| [x apt proxy](/mod/apt/proxy.md) | 显示或更改 apt 当前使用的代理 |
| [x apt fz](/mod/apt/fz.md) | 使用 fzf 作为交互式 UI 来选择需要安装的应用 |
| [x apt install](/mod/apt/install.md) | 安装软件或应用 |
| [x apt ls](/mod/apt/ls.md) | 列出已安装软件 |
| [x apt la](/mod/apt/la.md) | 列出可安装的软件，相当于 `x apt ls -A` |
