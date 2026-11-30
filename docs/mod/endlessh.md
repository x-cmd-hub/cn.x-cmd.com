---
url: /mod/endlessh.md
---
# x endlessh

endlessh 模块是基于 Docker 为 endlessh-go 提供快速启动和管理功能的封装模块。

endlessh-go (https://github.com/shizunge/endlessh-go) 是一个基于 Go 语言实现的蜜罐工具，它继承了 endlessh 的强大特性，例如，通过延迟响应使恶意扫描工具或自动化攻击脚本处于挂起状态，以此消耗攻击者的时间和资源。

不同于 endlessh，它可以导出 Prometheus 指标和 Grafana 仪表板，为用户提供更为直观的攻击源可视化功能（需要使用可视化仪表板的用户，可以在 endlessh-go 的 Github 仓库中找到详细的步骤）。

## 例子

使用默认配置创建并运行 endlessh 容器

```sh
x endlessh run
```

创建并运行一个名为 'test' 的 endlessh 容器

```sh
x endlessh run --name test
```

使用 ssh 连接到运行在 2222 端口的 endlessh 容器

```sh
x endlessh test
```

查看 endlessh 容器的运行日志

```sh
x endlessh log
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x endlessh run](/mod/endlessh/run.md) | 创建并运行 endlessh 容器 |
| [x endlessh test](/mod/endlessh/test.md) | 使用 ssh 连接到正在运行的 endlessh 容器 |
| [x endlessh log](/mod/endlessh/log.md) | 查看 endlessh 容器的运行日志 |
| [x endlessh status](/mod/endlessh/status.md) | 查看 endlessh 容器的状态信息 |
| [x endlessh stop](/mod/endlessh/stop.md) | 停止 endlessh 容器 |
| [x endlessh restart](/mod/endlessh/restart.md) | 重新启动 endlessh 容器 |
