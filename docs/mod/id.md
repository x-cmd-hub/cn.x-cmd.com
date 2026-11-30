---
url: /mod/id.md
---
# x id

增强版 `id` 命令，提供彩色结构化输出。

以可读格式显示用户 ID、组 ID 和所属组。

输出结构化，既易于显示，也便于 grep 过滤。



自动检测 TTY，管道输出时禁用颜色。

未知选项自动回退到原生 `id` 命令。


::: tip 输出字段说明：
- uid: 用户 ID 和用户名
- gid: 主组 ID 和组名
- groups: 所有附属组
:::


## 例子

显示当前用户的 UID、GID 和所属组（彩色输出）

```sh
x id
```

显示指定用户的身份信息

```sh
x id root
```

执行原生 id 命令并传递参数

```sh
x id --exec -u
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x id cat](/mod/id/cat.md) | 格式化显示用户身份（默认） |
| [x id uid](/mod/id/uid.md) | 仅显示数字 UID |
| [x id uid_](/mod/id/uid_.md) | 将 UID 结果存入 x_ 变量 |
| [x id gid](/mod/id/gid.md) | 仅显示数字 GID |
| [x id gid_](/mod/id/gid_.md) | 将 GID 结果存入 x_ 变量 |
