---
url: /mod/line.md
---
# x line

行处理函数


::: tip
大多数子命令有 `_` 后缀变体，将结果存入 `x_` 变量供脚本使用（如 `join_`、`count_`、`indexof_`）。
:::

::: tip
可用 `x uni`、`x uno`、`x duo` 作为 `x line uni` 等的快捷方式，属于集合计算。
:::

::: tip
`from` 和 `split` 系列使用纯 shell 实现以避免调用外部命令。字符串过大时请使用 `tr`。
:::


## 例子

流式去重（类似 `sort | uniq` 但更快）。

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

使用分隔符连接行。

```sh
seq 5 | x line join ", "
```

用前缀和后缀包裹每行。

```sh
seq 3 | x line wrap "[" "]"
```

使用 printf 格式化每行。

```sh
seq 3 | x line prf "item_%s\n"
```

将每个参数打印在新的一行。

```sh
x line prln a b c
```

将行两两分组（输出：pair 1 2, pair 3 4, pair 5 6）。

```sh
seq 6 | x line args -n 2 'echo pair $1 $2'
```

过滤掉匹配模式的行。

```sh
seq 10 | x line minus 3 5 7
```

将冒号分隔的字符串拆分为多行。

```sh
x line from "$PATH"
```

按自定义分隔符拆分字符串。

```sh
x line split ";" "a;b;c"
```

查找第一个匹配的行号。

```sh
x line indexof pattern file.txt
```

统计文件行数。

```sh
x line count LICENSE .gitignore
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x line uni](/mod/line/uni.md) | 流式去重：从标准输入读取数据，保留首次出现的行并输出，使用集合实现 O(1) 去重，无需排序，比 `sort | uniq` 更高效。 |
| [x line duo](/mod/line/duo.md) | 从标准输入中查找并打印重复的行，保留第二次出现的顺序。支持 `-f 字段` 检查特定字段和 `-s 分隔符` 自定义字段分隔符。 |
| [x line uno](/mod/line/uno.md) | 从标准输入中查找并打印只出现一次的行，保留第一次出现的顺序。 |
| [x line join](/mod/line/join.md) | 使用指定的分隔符连接标准输入中的所有行。支持 `--noblank` 跳过空行，以及可选的 `begin`/`end` 参数包裹每个元素。 |
| [x line wrap](/mod/line/wrap.md) | 用前缀和后缀包裹标准输入中的每一行。 |
| [x line count](/mod/line/count.md) | 统计标准输入或文件的行数，相当于 `wc -l` 但只输出数字。 |
| [x line prf](/mod/line/prf.md) | 使用 printf 风格的格式字符串格式化并打印标准输入中的每一行。 |
| [x line prln](/mod/line/prln.md) | 将参数作为单独的行打印输出。 |
| [x line minus](/mod/line/minus.md) | 从标准输入过滤行，移除与指定模式匹配的行。 |
| [x line args](/mod/line/args.md) | 将标准输入的行分组为每 n 行一批，使用 shell 函数处理每批数据。 |
| [x line arg1](/mod/line/arg1.md) | 将标准输入的每行作为 $1 传给 shell 函数，每次处理一行。 |
| [x line from](/mod/line/from.md) | 解析分隔字符串并将每个元素打印在新的一行。自动识别冒号、逗号或空格作为分隔符。 |
| [x line fromcomma](/mod/line/fromcomma.md) | 解析逗号分隔的字符串并将每个元素打印在新的一行。 |
| [x line fromcolon](/mod/line/fromcolon.md) | 解析冒号分隔的字符串并将每个元素打印在新的一行。 |
| [x line fromeq](/mod/line/fromeq.md) | 解析等号分隔的字符串并将每个元素打印在新的一行。常用于解析 key=value 形式的数据，如环境变量。 |
| [x line split](/mod/line/split.md) | 使用指定的分隔符拆分字符串并将每个元素打印在新的一行。 |
| [x line indexof](/mod/line/indexof.md) | 查找第一个包含目标字符串的行号。 |
| [x line contain](/mod/line/contain.md) | 检查文件或标准输入是否包含目标字符串，找到则返回 0。 |
