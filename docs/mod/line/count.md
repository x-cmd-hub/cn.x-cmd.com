---
url: /mod/line/count.md
---
# x line count

统计标准输入或文件的行数，相当于 `wc -l` 但只输出数字。


::: tip
脚本开发可用 `count_`
:::


## 例子

统计多个文件的行数（打印总计）。

```sh
x line count LICENSE .gitignore
```

统计标准输入的行数。

```sh
x line count <LICENSE
```

## 使用

```sh
x line count
```