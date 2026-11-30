---
url: /mod/tailer/sublist.md
---
# x tailer sublist

列出所有订阅者

## 例子

示例: 列出所有订阅者

```sh
x tailer sublist /tmp/subscriptions
```

示例: 仅列出一次性订阅者

```sh
x tailer sublist --once /tmp/subscriptions
```

示例: 仅列出长期订阅者

```sh
x tailer sublist --always /tmp/subscriptions
```

## 使用

```sh
x tailer sublist [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 订阅目录路径 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--once` | 仅列出一次性订阅者 |
| `--always` | 仅列出长期订阅者 |
