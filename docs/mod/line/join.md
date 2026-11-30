---
url: /mod/line/join.md
---
# x line join

使用指定的分隔符连接标准输入中的所有行。支持 `--noblank` 跳过空行，以及可选的 `begin`/`end` 参数包裹每个元素。


::: tip
脚本开发可用 `join_`
:::


## 例子

使用逗号和空格连接行。

```sh
echo -e "a\nb\nc" | x line join ", "
```

使用管道符连接行。

```sh
seq 3 | x line join " | "
```

连接行时跳过空行。

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## 使用

```sh
x line join
```