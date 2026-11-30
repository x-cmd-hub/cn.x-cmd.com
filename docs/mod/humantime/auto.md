---
url: /mod/humantime/auto.md
---
# x humantime auto

自动识别输入类型并转换（默认子命令）

## 例子

示例: 整数自动转为 1h

```sh
x humantime 3600
```

示例: 字符串自动转为 9000秒

```sh
x humantime 2h30m
```

## 使用

```sh
x humantime auto <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 时间值（整数转为可读格式，字符串转为秒数） |
