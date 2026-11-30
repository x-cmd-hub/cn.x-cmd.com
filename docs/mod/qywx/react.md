---
url: /mod/qywx/react.md
---
# x qywx react

监听企业微信消息，根据指定模式自动回复消息

## 例子

启动默认模式（echo模式），原文返回

```sh
x qywx react
```

启动交互式指令模式，将收到的消息作为命令执行并返回结果

```sh
x qywx react --runner repl
```

启动简单回显服务，测试通信是否正常

```sh
x qywx react --runner echo
```

## 使用

```sh
x qywx react [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | 响应器超时时间 |
| `--runner` &lt;name&gt; |  | 响应器运行模式 |
