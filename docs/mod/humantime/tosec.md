---
url: /mod/humantime/tosec.md
---
# x humantime tosec

将可读时间格式转为秒数（默认整数，带 --decimal 显示三位小数）


::: info
不支持 `mo`（month）和 `y`（year）— 为避免歧义和易于理解，`tosec_` 只处理纯时长单位。
:::


## 例子

示例: 2小时30分钟转为 9000秒（整数）

```sh
x humantime tosec 2h30m
```

示例: 带小数输出 9000.000

```sh
x humantime tosec --decimal 2h30m
```

示例: 1天转为 86400秒

```sh
x humantime tosec 1d
```

## 使用

```sh
x humantime tosec <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 时间字符串（如 1d, 2h30m, 90s） |
