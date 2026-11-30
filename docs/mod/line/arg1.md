---
url: /mod/line/arg1.md
---
# x line arg1

将标准输入的每行作为 $1 传给 shell 函数，每次处理一行。

## 例子

为每行添加 "item" 前缀（输出 "item 1"、"item 2" 等）。

```sh
seq 5 | x line arg1 'echo item $1'
```

处理每行并显示 $1 的值。

```sh
printf "%s\n" a b c | x line arg1 'echo got $1'
```

## 使用

```sh
x line arg1
```