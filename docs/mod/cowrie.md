---
url: /mod/cowrie.md
---
# x cowrie

cowrie 模块是基于 docker 为 cowrie 提供快速启动和管理功能的封装模块，帮助用户轻松搭建并测试自己的蜜罐环境。

cowrie (https://github.com/cowrie/cowrie) 是一个开源的交互式蜜罐项目。它能模拟真实的 SSH 和 Telnet 服务环境，允许攻击者在蜜罐中自由活动，并记录其所有行为，以便后续分析攻击者的攻击模式和收集恶意代码。

## 例子

使用默认配置创建并运行 cowrie 容器

```sh
x cowrie run
```

创建并运行一个名为 'test' 的 cowrie 容器

```sh
x cowrie run --name test
```

使用 ssh 连接到运行在 2223 端口的 cowrie 容器

```sh
x cowrie test
```

查看 cowrie 容器的运行日志

```sh
x cowrie log
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cowrie run](/mod/cowrie/run.md) | 创建并运行 cowrie 容器 |
| [x cowrie test](/mod/cowrie/test.md) | 使用 ssh 连接到正在运行的 cowrie 容器 |
| [x cowrie log](/mod/cowrie/log.md) | 查看 cowrie 容器的日志 |
| [x cowrie status](/mod/cowrie/status.md) | 查看 cowrie 容器的状态信息 |
| [x cowrie stop](/mod/cowrie/stop.md) | 停止 cowrie 容器 |
| [x cowrie restart](/mod/cowrie/restart.md) | 重新启动 cowrie 容器 |
