---
url: /mod/epoch/minus.md
---
# x epoch minus

计算时间戳差值，支持人类可读格式输出


::: tip
想知道任务跑了多久？开头 `start=$(x epoch ms)`，结尾 `x epoch minus "$start"`；加 -H 出 1h30m 格式
:::

::: tip
想对比两个时间戳？`x epoch minus 1710000000 1700000000` 直接给差值
:::


## 例子

示例: 该时间戳距今的秒数

```sh
x epoch minus 1710000000
```

示例: 两个时间戳的差值（10,000 秒）

```sh
x epoch minus 1710000000 1700000000
```

示例: 以 1h30m 格式输出时间差

```sh
x epoch minus -H 1710000000
```

## 使用

```sh
x epoch minus
```