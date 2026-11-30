---
url: /mod/line/split.md
---
# x line split

使用指定的分隔符拆分字符串并将每个元素打印在新的一行。


::: tip
脚本开发可用 `split_`
:::


## 例子

拆分分号分隔的字符串。

```sh
x line split ";" "a;b;c"
```

按多字符分隔符拆分。

```sh
x line split "::" "one::two::three"
```

## 使用

```sh
x line split
```