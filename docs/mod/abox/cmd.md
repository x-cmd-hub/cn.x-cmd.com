---
url: /mod/abox/cmd.md
---
# x abox cmd

在容器中执行命令（非交互式）


::: tip 在指定容器中执行命令，不分配 TTY。
如果不指定命令，默认执行 bash。

如果不指定容器名称，默认使用名为 "abox-0" 的容器。
:::


## 例子

在 mybox 容器中执行 ls -la

```sh
x abox cmd -n mybox ls -la
```

在默认容器中以 root 执行 apt update

```sh
x abox cmd -r apt update
```

## 使用

```sh
x abox cmd [OPTIONS] [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要执行的命令 |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-n`, `--name` |  | 容器名称 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-r`, `--root` | 以 root 用户执行命令 |
