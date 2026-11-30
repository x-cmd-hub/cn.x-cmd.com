---
url: /mod/tailer/sub.md
---
# x tailer sub

订阅消息到指定队列

## 例子

示例: 订阅 mymq 队列

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

示例: 一次性订阅 mymq 队列

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## 使用

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 订阅目录路径 |
| `#2` | 订阅者名称 |
| `#3` | 消息队列文件夹路径 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--once` | 一次性订阅，发布后即自动取消订阅 |
