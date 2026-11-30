---
url: /mod/sd.md
---
# x sd

sd（search & displace）是一种查找和替换文本工具，使用常见的正则表达式语法，类似于 sed，但专注于替换操作，从而使用起来更直观、更易读。

该模块主要通过 fzf 以交互方式预览文本内容的更改，使用户能够动态查看表达式变更的效果，同时增加了免安装直接使用的功能。

在 fzf 预览窗口中，通过快捷键 `ctrl-s` 还可以使用 diff 来查看文本内容中的上下文差异。

## 例子

交互式查看表达式查找和替换文本的效果

```sh
x sd <test.txt
```

结合 fzf 预览对 test.txt 文件内容进行的修改

```sh
x sd --fzfapp test.txt
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x sd --fzfapp](/mod/sd/--fzfapp.md) | 使用 fzf 为 sd 提供交互式 APP |
| [x sd --cmd](/mod/sd/--cmd.md) | 直接运行 sd 命令 |
