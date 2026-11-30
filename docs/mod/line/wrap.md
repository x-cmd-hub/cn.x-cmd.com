---
url: /mod/line/wrap.md
---
# x line wrap

用前缀和后缀包裹标准输入中的每一行。


::: tip
脚本开发可用 `wrap_`
:::


## 例子

用方括号包裹行。

```sh
seq 3 | x line wrap "[" "]"
```

用双引号包裹行。

```sh
seq 3 | x line wrap "\"" "\""
```

## 使用

```sh
x line wrap
```