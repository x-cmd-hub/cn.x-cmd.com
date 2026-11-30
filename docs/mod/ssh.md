---
url: /mod/ssh.md
---
# x ssh

为 SSH 连接提供增强功能，支持向远程主机部署 x-cmd 工具。

## 例子

示例: 向远程主机部署 x-cmd 工具

```sh
x ssh setup user@hostname
```

## 使用

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 主机 |
| `#n` | 继承 `ssh` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ssh setup](/mod/ssh/setup.md) | 向远程主机部署 x-cmd 工具 |
