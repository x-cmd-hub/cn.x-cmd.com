---
url: /mod/install/--sys.md
---
# x install --sys

使用系统包管理器安装（brew、apt、dnf、apk 等）

## 例子

使用系统包管理器安装 bun

```sh
x install --sys bun
```

打印系统包管理器安装 bun 的命令

```sh
x install --sys --printcmd bun
```

直接使用系统包管理器安装 bun（不查找收录的安装方法）

```sh
x install --sys --direct bun
```

## 使用

```sh
x install --sys [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要安装的软件名 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--direct` | 不查找收录的安装方法，直接使用系统包管理器尝试安装 |
| `--printcmd`, `--dry-run` | 打印系统包管理器的安装命令但不执行 |
