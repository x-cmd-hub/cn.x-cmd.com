---
url: /mod/feishu/parse.md
---
# x feishu parse

解析飞书消息数据，自动下载媒体文件

## 例子

解析群 oc_xxxxx 第 1 到 10 行消息记录

```sh
x feishu bot parse oc_xxxxx 1:10
```

解析群 oc_xxxxx 第 5 行起的消息记录

```sh
x feishu bot parse oc_xxxxx 5
```

## 使用

```sh
x feishu parse <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 飞书群或会话 ID |
| `#2` | 消息行号范围，格式为 start:end 或 start |
