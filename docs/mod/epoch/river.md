---
url: /mod/epoch/river.md
---
# x epoch river

时间之河上的几个坐标

## 例子

示例: 打印参考年份的 epoch 列表（TSV，pipe 时自动；TTY 自动对齐）

```sh
x epoch river
```

示例: pipe 给 column 出表（--tsv 等价于 -s $'\t'）

```sh
x epoch river | x column -t --tsv
```

## 使用

```sh
x epoch river
```