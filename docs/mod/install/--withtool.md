---
url: /mod/install/--withtool.md
---
# x install --withtool

使用指定的包管理器安装


::: tip 默认查找收录的安装方法。加 --direct 不查找收录的安装方法，直接调用包管理器：
x install --withtool brew bun — 查找 brew 安装 bun 的收录方法

x install --withtool brew --direct bun — 直接用 brew 安装 bun
:::


## 例子

使用 brew 安装 vim 和 bun

```sh
x install --withtool brew vim bun
```

打印 brew 安装 vim 和 bun 的命令但不执行

```sh
x install --withtool brew --printcmd vim bun
```

直接用 brew 安装 bun（不查找收录的安装方法）

```sh
x install --withtool brew --direct bun
```

## 使用

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 包管理器名称（brew、apt、npm、pip、go、cargo、pixi、pkgx 等） |
| `#2` | 要安装的软件名 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--direct` | 不查找收录的安装方法，直接使用指定包管理器尝试安装 |
| `--printcmd` | 打印指定包管理器的安装命令但不执行 |
