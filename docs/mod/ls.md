---
url: /mod/ls.md
---
# x ls

增强版的 ls 命令，可以更方便地查看文件信息和系统信息

## 例子

示例: 用app查看文件夹及文件信息

```sh
x ls :app
```

示例: 查看cpu信息

```sh
x ls :cpu
```

示例: 查看内存信息

```sh
x ls :mem
```

示例: 查看进程信息

```sh
x ls :proc
```

示例: 查看PATH信息

```sh
x ls :path
```

## 使用

```sh
x ls [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 文件路径 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ls :cpu](/mod/ls/:cpu.md) | 查看cpu信息 |
| [x ls :mem](/mod/ls/:mem.md) | 查看虚拟内存信息 |
| [x ls :proc](/mod/ls/:proc.md) | 查看进程信息 |
| [x ls :path](/mod/ls/:path.md) | 查看PATH信息 |
| [x ls :app](/mod/ls/:app.md) | 用app查看文件夹及文件 |
