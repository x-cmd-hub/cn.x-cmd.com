---
url: /mod/shortcut.md
---
# x shortcut

一次配置，永久生效。支持 ash、bash、csh、dash、elvish、fish、nu、xonsh 等主流 Shell。

设置短名替代长命令，如 `xd` 替代 `x docker`，`ll` 替代 `ls -lah`。


::: tip
- 短名存储在 YAML 配置文件中，编译生成各 Shell 专用代码
- 使用 `x shortcut set --x-cmd <cmd>` 创建 x-cmd 集成的短名
- 使用 `x shortcut compile <shell>` 编译生成对应 Shell 的别名代码
- 使用 `x shortcut ls` 查看所有短名
:::


## 例子

设置 xd 短名指向 x docker

```sh
x shortcut set --x-cmd docker xd
```

设置 ll 短名指向 ls -lah

```sh
x shortcut set --cmd 'ls -lah' ll
```

列出所有短名

```sh
x shortcut ls
```

以人类可读格式查看配置

```sh
x shortcut get --format human <name>
```

删除 mac 短名

```sh
x shortcut unset mac
```

启用 mac 短名

```sh
x shortcut enable mac
```

禁用 mac 短名

```sh
x shortcut disable mac
```

将 m 重命名为 mcli

```sh
x shortcut rename m mcli
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shortcut set](/mod/shortcut/set.md) | 设置短名和指向的命令字符串 |
| [x shortcut unset](/mod/shortcut/unset.md) | 删除短名 |
| [x shortcut get](/mod/shortcut/get.md) | 获取短名配置内容 |
| [x shortcut cat](/mod/shortcut/cat.md) | 查看短名配置文件内容 |
| [x shortcut init](/mod/shortcut/init.md) | 初始化当前环境可用的短名 |
| [x shortcut ls](/mod/shortcut/ls.md) | 列出所有短名 |
| [x shortcut rename](/mod/shortcut/rename.md) | 重命名短名 |
| [x shortcut disable](/mod/shortcut/disable.md) | 禁用短名 |
| [x shortcut enable](/mod/shortcut/enable.md) | 启用短名 |
| [x shortcut compile](/mod/shortcut/compile.md) | 将短名配置编译生成指定 Shell 的代码文件 |
| [x shortcut default](/mod/shortcut/default.md) | 重置使用默认短名配置文件 |
| [x shortcut default_merge](/mod/shortcut/default_merge.md) | 合并使用默认短名配置文件 |
