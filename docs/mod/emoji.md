---
url: /mod/emoji.md
---
# x emoji

罗列 emoji

## 例子

示例: 以交互式 app 查看所有表情符号

```sh
x emoji
```

示例: 列出所有表情符号

```sh
x emoji ls
```

示例: 列出 smileys/face-smiling 组的表情

```sh
x emoji ls smileys face-smiling
```

示例: 以 CSV 格式列出 smileys 组表情

```sh
x emoji ls smileys --csv
```

示例: 以表格形式列出表情符号

```sh
x emoji ls --table
```

示例: 列出所有表情符号分组

```sh
x emoji ls --group
```

示例: 更新本地 emoji 资源包

```sh
x emoji update
```

示例: 查看 emoji 资源包缓存路径

```sh
x emoji which
```
## 介绍



emoji 模块用于展示 emoji 表情。


1. 以 tui app 的方式展示 emoji：
    - 用户可以在交互式终端通过搜索 emoji 的关键词来找到相应的 emoji
    - 或者，在分类中通过快捷键 f 过滤来查看指定 emoji 的类型
2. 按类别展示 emoji：用户可以使用 `--group` 参数来查看所有 emoji 的分组。



## 结合 theme feature 使用



通过 theme 的 emoji 特性，用户可以在 theme 的 prompt 加上有趣的 emoji
```
# 例如，加入国旗
x theme feature use emoji "🇨🇳 "
```

详情可以看 [theme 关于 emoji 的介绍](/theme/emoji.md)

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x emoji ls](/mod/emoji/ls.md) | 列出emoji |
| [x emoji update](/mod/emoji/update.md) | 更新本地的 emoji 资源包 |
| [x emoji which](/mod/emoji/which.md) | 查看 emoji 资源包的缓存路径 |
