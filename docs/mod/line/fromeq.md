---
url: /mod/line/fromeq.md
---
# x line fromeq

解析等号分隔的字符串并将每个元素打印在新的一行。常用于解析 key=value 形式的数据，如环境变量。


::: tip
脚本开发可用 `fromeq_`
:::


## 例子

解析等号分隔的字符串，每个打印在新的一行。

```sh
x line fromeq "a=b=c"
```

解析环境变量（如 HOME=/home/user）。

```sh
x line fromeq "$HOME"
```

## 使用

```sh
x line fromeq
```