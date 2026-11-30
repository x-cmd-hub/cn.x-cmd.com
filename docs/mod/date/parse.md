---
url: /mod/date/parse.md
---
# x date parse

将格式化时间字符串解析为 epoch 时间戳（默认 fmt='%Y-%m-%dT%H:%M:%S%z'，未指定时区则用系统 TZ）

## 使用

```sh
x date parse <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 时间字符串（必填） |
| `#2` | 自定义 fmt 格式，可选；支持 %Y %y %m %d %H %M %S %z %:z %% |
