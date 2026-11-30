---
url: /mod/humantime/toms.md
---
# x humantime toms

将可读时间格式转为毫秒数（如 2h30m → 9000000）

## 例子

示例: 2小时30分钟转为 9000000毫秒

```sh
x humantime toms 2h30m
```

示例: 1秒转为 1000毫秒

```sh
x humantime toms 1s
```

## 使用

```sh
x humantime toms <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 时间字符串（如 1d, 2h30m, 90s） |
