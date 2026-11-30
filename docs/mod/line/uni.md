---
url: /mod/line/uni.md
---
# x line uni

流式去重：从标准输入读取数据，保留首次出现的行并输出，使用集合实现 O(1) 去重，无需排序，比 `sort | uniq` 更高效。

## 例子

对两个数字列表（1 2 3 和 3 2 1）进行去重，输出唯一序列 1 2 3。

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

显示在 /bin 和 /usr/bin 中的所有命令，同名命令只显示一次。

```sh
{ ls /bin /usr/bin; } | x line uni
```

## 使用

```sh
x line uni
```