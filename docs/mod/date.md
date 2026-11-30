---
url: /mod/date.md
---
# x date

获取当前时间、按格式转换时间戳、计算时间差


::: tip 默认以 ISO 格式输出当前时间（等价于 x date dump）
省略 --&lt;fmt&gt; 时使用 ISO 格式；省略 &lt;timestamp&gt; 时使用当前时间

支持秒级/毫秒级/小数时间戳（1743038674 / 1743038674123 / 1743038674.123）
:::

::: tip
对于开发者，可以使用 timestamp_ 进行加速
:::


## 例子

示例: 以 ISO 格式输出当前时间（默认 dump 行为）

```sh
x date dump
```

示例: 字符串格式，适合文件名

```sh
x date dump --str
```

示例: UTC 短格式 ID

```sh
x date dump --vlid
```

示例: 时间戳转 ISO 格式（支持秒/毫秒/小数）

```sh
x date dump --iso 1743038674
```

示例: 用 strftime 风格自定义格式输出

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

示例: 获取当前时间戳（秒）

```sh
x date timestamp
```

示例: ISO 时间字符串转时间戳

```sh
x date timestamp '2026-03-27 12:00:00'
```

示例: 日期字符串转时间戳

```sh
x date iso2ts '2026-03-27'
```

示例: vlid 短格式 ID 转时间戳

```sh
x date vlid2ts '260327_092434'
```

示例: 计算两个日期相差天数

```sh
x date diff '2026-01-01' '2026-03-27'
```

示例: 计算指定日期到今天的距离

```sh
x date diff '2026-03-27'
```

示例: 计算两个 epoch 时间之差（秒）

```sh
x date minus 1743038674 1743000000
```

示例: 用人类可读格式显示时间差

```sh
x date minus --human 1743038674 1743000000
```

示例: 按天计算时间差

```sh
x date minus --day 1743038674 1743000000
```

示例: 两个日期字符串相减

```sh
x date minus --human '2025-03-27' '2025-03-26'
```

示例: 将 ISO 时间字符串解析为时间戳

```sh
x date parse '2026-03-27T09:24:34+0800'
```

示例: 用自定义 fmt 解析时间字符串

```sh
x date parse --fmt '%Y/%m/%d' '2026/03/27'
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x date dump](/mod/date/dump.md) | 格式化输出当前时间或时间戳；省略 --&lt;fmt&gt; 时默认为 ISO 格式 |
| [x date timestamp](/mod/date/timestamp.md) | 获取当前时间戳（秒级），或将时间字符串转换为时间戳（支持多种 ISO 格式） |
| [x date timestamp_](/mod/date/timestamp_.md) | 获取当前时间戳保存到变量 x_，或转换时间字符串为时间戳（非输出形式） |
| [x date iso2ts](/mod/date/iso2ts.md) | 将 ISO 格式时间字符串转换为时间戳（秒级） |
| [x date vlid2ts](/mod/date/vlid2ts.md) | 将 vlid 格式（YYMMDD_hhmmss）转换为时间戳（秒级） |
| [x date parse](/mod/date/parse.md) | 将格式化时间字符串解析为 epoch 时间戳（默认 fmt='%Y-%m-%dT%H:%M:%S%z'，未指定时区则用系统 TZ） |
| [x date diff](/mod/date/diff.md) | 计算两个日期之间的天数差（单参数则计算到今天的距离） |
| [x date minus](/mod/date/minus.md) | 计算两个时间之差（输出秒数、人类可读时长、或天数）；支持 epoch 秒数或日期字符串；单参数则与当前时间作差 |
