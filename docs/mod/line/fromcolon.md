---
url: /mod/line/fromcolon.md
---
# x line fromcolon

解析冒号分隔的字符串并将每个元素打印在新的一行。


::: tip
脚本开发可用 `fromcolon_`
:::


## 例子

解析冒号分隔的值，每个打印在新的一行。

```sh
x line fromcolon "a:b:c:d"
```

解析 PATH 环境变量。

```sh
x line fromcolon "$PATH"
```

## 使用

```sh
x line fromcolon
```