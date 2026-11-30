---
url: /mod/humantime.md
---
# x humantime

在秒数和人性化时间格式之间互相转换。

支持自动识别输入类型（整数转为可读格式，字符串转为秒数）。

常用于计算缓存过期时间、显示持续时间等场景。



时间单位：d(天), h(小时), m(分钟), s(秒)


::: tip **自动模式**: 直接输入时间，自动识别类型转换
- 整数（如 3600）→ 转为可读格式（1h）
- 字符串（如 2h30m）→ 转为秒数（9000）



**显式子命令**: fromsec, tosec, toms, in, auto

**内部函数**: fromsec_, tosec_（返回 x_ 变量，不输出）



**单位约定**:
- d(天) h(小时) m(分钟) s(秒) — 全小写，`m` 永远是 minute（`x sleep 1m` 不可让步）
- month 不在 `tosec_` 里支持 — month 是 calendar 语义（28/29/30/31 天 + 闰年 Feb 29），折成固定秒数是撒谎
- year (`y`) 同理不在 `tosec_` 里
- 需要 calendar 维度分解时用 `tovar__`（内部函数），month 用 2-char `mo` 表示，**不**借 strftime 的 `m`/`M` — strftime 是 format spec（`%m`=「这个时刻的月份数字」），不是 unit spec（`1m`=「1 个月时长」），借字母是 category error
:::


## 例子

示例: 3600秒转为可读格式（自动识别）

```sh
x humantime 3600
```

示例: 2小时30分钟转为秒数（自动识别）

```sh
x humantime 2h30m
```

示例: 显式使用 fromsec 子命令转时间格式

```sh
x humantime fromsec 86400
```

示例: 1天12小时转为秒数

```sh
x humantime tosec 1d12h
```

示例: 判断240秒是否在5分钟内（返回0表示在范围内）

```sh
x humantime in 5m 240
```

示例: 无参数时使用当前时间戳（EPOCHSECONDS）

```sh
x humantime
```

示例: 支持小数秒（3661.5秒 = 1h1m1.5s）

```sh
x humantime 3661.5
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x humantime fromsec](/mod/humantime/fromsec.md) | 将秒数转为可读时间格式（如 3600 → 1h） |
| [x humantime tosec](/mod/humantime/tosec.md) | 将可读时间格式转为秒数（默认整数，带 --decimal 显示三位小数） |
| [x humantime toms](/mod/humantime/toms.md) | 将可读时间格式转为毫秒数（如 2h30m → 9000000） |
| [x humantime in](/mod/humantime/in.md) | 判断给定秒数是否在指定时间范围内 |
| [x humantime auto](/mod/humantime/auto.md) | 自动识别输入类型并转换（默认子命令） |
