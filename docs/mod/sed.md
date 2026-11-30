---
url: /mod/sed.md
---
# x sed

sed（Stream Editor）是一个强大的文本处理工具，支持以流的方式处理大量文本，适用于文件内容的搜索、替换、插入和删除等操作。

该模块主要通过 fzf 以交互方式预览文本内容的更改，使用户能够动态查看表达式变更的效果。

在 fzf 预览窗口中，通过快捷键 `ctrl-s` 还可以使用 diff 来查看文本内容中的上下文差异。

## 例子

Example: 交互式查看表达式查找和替换文本的效果

```sh
x sed <test.txt
```

Example: 结合 fzf 预览对 test.txt 文件内容的修改

```sh
x sed --fzfapp test.txt
```

Example: 将 'world' 替换为 'universe'

```sh
echo "hello world" | x sed 's/world/universe/'
```

Example: 全局替换文件中所有 'foo' 为 'bar'

```sh
x sed 's/foo/bar/g' file.txt
```

Example: 打印文件的第 2 到 5 行

```sh
x sed -n '2,5p' file.txt
```

Example: 删除包含 pattern 的行

```sh
x sed '/pattern/d' file.txt
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x sed --fzfapp](/mod/sed/--fzfapp.md) | 使用 fzf 为 sed 提供交互式 APP |
| [x sed --cmd](/mod/sed/--cmd.md) | 直接运行 sed 命令 |
