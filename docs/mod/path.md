---
url: /mod/path.md
---
# x path

命令行处理 PATH 变量，支持添加、删除、去重等操作

## 例子

示例: 使用交互式 app 查看 PATH 变量中引入的文件目录

```sh
x path
```

示例: 在 PATH 变量的最前面添加 /usr/bin 目录

```sh
x path unshift /usr/bin
```

示例: 在 PATH 变量的最后面添加目录

```sh
x path push /usr/local/bin
```

示例: 移除 PATH 变量中重复的文件目录

```sh
x path uniq
```

示例: 移除 PATH 变量引入 /bin 目录

```sh
x path rm /bin
```

示例: 移除 PATH 变量中最后面的文件目录

```sh
x path pop
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x path ls](/mod/path/ls.md) | 列出 PATH 变量引入的文件目录 |
| [x path unshift](/mod/path/unshift.md) | 在 PATH 变量的最前面添加新文件目录 |
| [x path push](/mod/path/push.md) | 在 PATH 变量的最后面添加新文件目录 |
| [x path uniq](/mod/path/uniq.md) | 移除 PATH 变量中重复的文件目录 |
| [x path pop](/mod/path/pop.md) | 移除 PATH 变量中最后面的文件目录 |
| [x path rm](/mod/path/rm.md) | 移除 PATH 变量引入的文件目录 |
