---
url: /mod/tailer/unsub.md
---
# x tailer unsub

取消订阅

## 例子

示例: 取消订阅 mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

示例: 取消一次性订阅 mymq

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## 使用

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 订阅目录路径 |
| `#2` | 订阅者名称 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--once` | 取消一次性订阅 |
