---
url: /mod/weixin/parse.md
---
# x weixin parse

解析微信消息数据，自动下载并解密媒体文件

## 例子

解析第 1 到 10 行消息记录

```sh
x weixin parse 1:10
```

解析第 5 行起的消息记录

```sh
x weixin parse 5
```

## 使用

```sh
x weixin parse <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 消息行号范围，格式为 start:end 或 start |
