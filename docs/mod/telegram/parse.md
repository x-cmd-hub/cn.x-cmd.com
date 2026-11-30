---
url: /mod/telegram/parse.md
---
# x telegram parse

解析 Telegram 消息数据，自动下载媒体文件

## 例子

解析群 -967810017 第 1 到 10 行消息记录

```sh
x telegram parse -967810017 1:10
```

解析群 -967810017 第 5 行起的消息记录

```sh
x telegram parse -967810017 5
```

## 使用

```sh
x telegram parse <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | Telegram 群 ID 或频道 ID |
| `#2` | 消息行号范围，格式为 start:end 或 start |
