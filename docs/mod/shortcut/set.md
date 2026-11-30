---
url: /mod/shortcut/set.md
---
# x shortcut set

设置短名和指向的命令字符串

## 例子

设置 xd 为指向执行 `x docker` 的短名

```sh
x shortcut set --x-cmd docker xd
```

设置 m 为指向执行 `x mac` 的短名

```sh
x shortcut set --x-cmd mac m
```

设置 ll 为指向执行 `ls -lah` 的短名

```sh
x shortcut set --cmd 'ls -lah' ll
```

设置 dps 为指向执行 `x docker ps` 的短名

```sh
x shortcut set --x-cmd 'docker ps' dps
```

设置 gs 为指向执行 `git status` 的短名

```sh
x shortcut set --cmd 'git status' gs
```

设置 gl 为指向执行 `git log --oneline -20` 的短名

```sh
x shortcut set --cmd 'git log --oneline -20' gl
```

设置 xd 的 advise 补全文件

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

在 openai 类别下设置 chat 短名

```sh
x shortcut set --category openai --x-cmd openai chat
```

## 使用

```sh
x shortcut set [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--platform` |  | 限制短名只在指定平台生效 |
| `--cmd` |  | 指定短名执行的命令，不可与 "--x-cmd" 同时使用 |
| `--x-cmd` |  | 指定短名执行的 x-cmd 模块命令，不可与 "--cmd" 同时使用 |
| `--category` |  | 指定短名的类别 |
| `--advise` |  | 指定短名指向的 advise 补全文件 |
| `--status` |  | 指定短名的状态 |
