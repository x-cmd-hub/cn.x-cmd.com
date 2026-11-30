---
url: /mod/epoch/day.md
---
# x epoch day

获取当前整数日序号（epoch/86400，同一日内多次调用结果一致）

## 例子

示例: 当前日序号(整数)

```sh
x epoch day
```

示例: 用日序号做路径分段(适合按天归档)

```sh
mkdir -p "$HOME/data/$(x epoch day)"
```

## 使用

```sh
x epoch day|day_
```