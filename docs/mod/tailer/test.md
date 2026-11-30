---
url: /mod/tailer/test.md
---
# x tailer test

测试 tailer 的吞吐量和延迟性能

## 例子

示例: 默认测试 10000 条消息

```sh
x tailer test
```

示例: 测试 50000 条消息

```sh
x tailer test --count 50000
```

示例: 设置 GC 阈值为 20000 条消息

```sh
x tailer test --gc 20000
```

示例: 设置批量写入大小为 500 条

```sh
x tailer test --batch-size 500
```

示例: 指定测试目录为 /tmp/tailer_test

```sh
x tailer test --dir /tmp/tailer_test
```

示例: 在 Docker 容器中运行发送端测试

```sh
x tailer test --docker
```

示例: 使用 bash:3 镜像测试

```sh
x tailer test --docker --docker-image bash:3
```

示例: 使用 bash:3 镜像和 bash shell 测试

```sh
x tailer test --docker --docker-image bash:3 --docker-shell bash
```

## 使用

```sh
x tailer test [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--count` |  | 发送的消息数量，默认 10000 |
| `--dir` |  | 测试目录路径，默认 ./.tmp |
| `--batch-size` |  | 批量写入文件的批次大小，默认 1000 |
| `--gc` |  | 队列 GC 阈值，处理超过此值后轮换队列文件，默认 10000 |
| `--docker-image` |  | Docker 镜像名称，默认 ubuntu |
| `--docker-shell` |  | Docker 容器内使用的 shell，默认 bash |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--docker` | 在 Docker 容器中运行发送端 |
