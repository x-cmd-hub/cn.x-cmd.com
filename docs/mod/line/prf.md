---
url: /mod/line/prf.md
---
# x line prf

使用 printf 风格的格式字符串格式化并打印标准输入中的每一行。

## 例子

为每行添加 "item_" 前缀。

```sh
seq 3 | x line prf "item_%s\n"
```

使用自定义模式格式化每行。

```sh
seq 10 10 30 | x line prf "%d -> %d\n"
```

## 使用

```sh
x line prf
```