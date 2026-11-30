---
url: /mod/seq.md
---
# x seq

生成数字序列，功能与 GNU seq 相同，但采用紧凑的冒号分隔范围语法（`start:step:end`），并支持对每个元素调用 shell 命令或注入函数。



与 GNU seq 的差异：
- 使用 `:` 作为范围分隔符——`x seq 1:10` 代替 `seq 1 10`
- 支持 shell 调用——传入 shell 表达式、`eval` 命令或函数名来处理每个数字
- 支持 awk 内联代码——用 `{ ... }` 调用 awk 进行迭代和处理
- 默认纯 shell 循环——无外部进程开销，适合小范围数据


::: tip
在 awk 模式中，循环变量为 `e`。例如 `{ print e ** 2; }` 打印平方。
:::

::: tip
使用 `awk` 前缀可传入完整的 awk 程序（含 BEGIN/END 块）：`x seq awk 1:10 '...'`。
:::

::: tip
范围语法：`end` → 1 到 end；`start:end` → start 到 end（自动步长）；`start:step:end` → 完全控制。
:::

::: tip
递减序列自动检测：`x seq 10:1` 生成 10, 9, …, 1（步长自动变为 -1）。
:::

::: tip
默认使用纯 shell 循环（不调用外部命令）——小范围数据避免进程启动开销。大数据量或复杂处理请用 `{ ... }` awk 模式。
:::

::: tip
递减序列自动检测（如 `x seq 10:1` 生成 10 到 1）。GNU seq 需显式指定负步长（`seq 10 -1 1`），`seq 10 1` 无输出。BSD seq 与 `x seq` 一样自动推断方向。
:::


## 例子

输出 1 到 10（等同于 `seq 1 10`）。

```sh
x seq 10
```

输出 5 到 10。

```sh
x seq 5:10
```

递减输出 10 到 1（自动步长 -1）。

```sh
x seq 10:1
```

以步长 5 输出 0, 5, 10, …, 50。

```sh
x seq 0:5:50
```

使用 awk 内联代码输出 1 到 10 的平方。

```sh
x seq 1:10 '{ print e ** 2; }'
```

使用 shell 算术表达式输出平方。

```sh
x seq 1:10 '"$((e**2))"'
```

用零填充输出 001 到 010。

```sh
x seq 1:10 eval 'printf "%03d\n" "$e"'
```

使用 shell 函数处理每个数字。

```sh
pow(){ printf "%s\n" "$((e**2))"; }; x seq 1:10 pow
```

完整 awk 模式带 BEGIN 块——迭代时累加 A。

```sh
x seq awk 1:10 '{ print (A+=10) "\t" e }; BEGIN{ A=1; }'
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x seq awk](/mod/seq/awk.md) | 使用 `x seq awk <range> '<awk-body>'` 运行完整的 awk 程序。迭代由 awk 内部驱动。awk 主体需定义 `iter(e)` 函数体（默认：`{ print e; }`）。可包含 BEGIN/END 块用于初始化和收尾。 |
