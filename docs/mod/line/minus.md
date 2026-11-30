---
url: /mod/line/minus.md
---
# x line minus

从标准输入过滤行，移除与指定模式匹配的行。

## 例子

从序列 1 到 5 中移除包含 '2' 的行。

```sh
seq 5 | x line minus 2
```

从序列中移除多行（3、5、7）。

```sh
seq 10 | x line minus 3 5 7
```

## 使用

```sh
x line minus
```