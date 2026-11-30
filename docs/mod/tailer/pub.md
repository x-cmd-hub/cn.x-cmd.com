---
url: /mod/tailer/pub.md
---
# x tailer pub

向所有订阅者发布消息

## 例子

示例: 向所有订阅者发布消息

```sh
x tailer pub /tmp/subscriptions "hello world"
```

示例: 仅向一次性订阅者发布消息

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## 使用

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 订阅目录路径 |
| `#2` | 要发布的消息（不能包含换行符） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--once` | 仅向一次性订阅者发布消息 |
