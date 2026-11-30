---
url: /mod/seq/awk.md
---
# x seq awk

使用 `x seq awk <range> '<awk-body>'` 运行完整的 awk 程序。迭代由 awk 内部驱动。awk 主体需定义 `iter(e)` 函数体（默认：`{ print e; }`）。可包含 BEGIN/END 块用于初始化和收尾。

## 例子

使用完整 awk 模式输出 2, 4, 6, 8, 10。

```sh
x seq awk 1:5 '{ print e * 2; }'
```

计算 1 到 5 的总和并输出结果。

```sh
x seq awk 1:5 '{ sum += e } END { print "sum =", sum }'
```

## 使用

```sh
x seq awk
```