---
url: /mod/tailer.md
---
# x tailer

为 Agent 设计的消息队列框架。



支持多 writer 单 reader 模式，用于 A2A (Agent to Agent) 场景的消息通信。


::: tip 使用 run 启动消息监听，使用 send 发送消息。
设置 ___X_CMD_TAILER_HANDLE 环境变量自定义消息处理器。
:::


## 例子

示例: 启动消息队列监听

```sh
x tailer run /tmp/mq
```

示例: 发送消息到队列

```sh
x tailer send /tmp/mq "hello world"
```

示例: 设置 GC 阈值为 20000 条消息

```sh
x tailer run --gc 20000 /tmp/mq
```

示例: 查询待处理消息数量

```sh
x tailer pending /tmp/mq
```

示例: 订阅 mymq 队列到订阅目录

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

示例: 一次性订阅，发布一次后自动取消

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

示例: 取消订阅 mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

示例: 向所有订阅者发布消息

```sh
x tailer pub /tmp/subscriptions
```

示例: 向一次性订阅者发布消息

```sh
x tailer pub --once /tmp/subscriptions
```

示例: 测试 10000 条消息的吞吐量和延迟

```sh
x tailer test --count 10000
```

示例: 在 Docker 容器中运行发送端测试

```sh
x tailer test --docker 10000
```

示例: 使用 bash:3 镜像和 sh shell 测试

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tailer run](/mod/tailer/run.md) | 启动消息队列监听，持续读取并处理消息 |
| [x tailer send](/mod/tailer/send.md) | 向消息队列发送消息 |
| [x tailer pending](/mod/tailer/pending.md) | 查询消息队列中待处理的消息数量 |
| [x tailer stop](/mod/tailer/stop.md) | 停止正在运行的消息队列监听 |
| [x tailer sub](/mod/tailer/sub.md) | 订阅消息到指定队列 |
| [x tailer unsub](/mod/tailer/unsub.md) | 取消订阅 |
| [x tailer pub](/mod/tailer/pub.md) | 向所有订阅者发布消息 |
| [x tailer test](/mod/tailer/test.md) | 测试 tailer 的吞吐量和延迟性能 |
| [x tailer sublist](/mod/tailer/sublist.md) | 列出所有订阅者 |
| [x tailer service](/mod/tailer/service.md) | 管理网关服务 |
