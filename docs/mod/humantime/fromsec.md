---
url: /mod/humantime/fromsec.md
---
# x humantime fromsec

将秒数转为可读时间格式（如 3600 → 1h）

## 例子

示例: 3600秒转为 1h

```sh
x humantime fromsec 3600
```

示例: 3661.5秒转为 1h1m1.5s

```sh
x humantime fromsec 3661.5
```

## 使用

```sh
x humantime fromsec <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 秒数（支持小数，如 3661.5） |
