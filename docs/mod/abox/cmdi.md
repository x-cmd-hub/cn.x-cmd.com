---
url: /mod/abox/cmdi.md
---
# x abox cmdi

在容器中执行命令（交互式）


::: tip 在指定容器中交互式执行命令，分配 TTY。
如果不指定命令，默认执行 bash。

如果不指定容器名称，默认使用名为 "abox-0" 的容器。
:::


## 例子

在 mybox 容器中启动交互式 bash

```sh
x abox cmdi -n mybox bash
```

在默认容器中以 root 启动交互式 bash

```sh
x abox cmdi -r bash
```

## 使用

```sh
x abox cmdi [OPTIONS] [FLAGS] <#1>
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
