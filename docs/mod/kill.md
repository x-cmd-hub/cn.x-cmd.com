---
url: /mod/kill.md
---
# x kill

增强版 kill 命令，支持递归杀死进程、按端口杀死进程、信号列表查看等功能

## 例子

以 TUI 方式查看当前系统所有可用的信号

```sh
x kill -l
```

以 JSON 格式列出所有信号

```sh
x kill -l --json
```

杀死所有监听 80 和 443 端口的进程

```sh
x kill byport
```

警告: 递归杀死进程 1234 及其所有子进程

```sh
x kill tree 1234
```

警告: 使用 KILL 信号递归杀死进程 1234

```sh
x kill tree -s KILL 1234
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x kill --ls](/mod/kill/--ls.md) | 列出可用的信号 |
| [x kill byport](/mod/kill/byport.md) | 根据端口杀死进程 (目前仅支持 80/443 端口) |
| [x kill byfp](/mod/kill/byfp.md) | 根据进程指纹验证后杀死进程 |
| [x kill tree](/mod/kill/tree.md) | 递归杀死进程及其所有子进程 |
