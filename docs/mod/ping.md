---
url: /mod/ping.md
---
# x ping

ping 网络连通性测试工具，用于测试主机是否可达。

支持多种可视化输出模式，包括热图、条形图等。

## 例子

Example: 默认 ping bing.com

```sh
x ping
```

Example: Ping bing.com

```sh
x ping bing.com
```

Example: 发送 4 个 ping 包到 8.8.8.8

```sh
x ping -c 4 8.8.8.8
```

Example: 以热图形式显示 ping 结果

```sh
x ping --heatmap 8.8.8.8
```

Example: 以条形图模式显示 ping 结果

```sh
x ping --bar bing.com
```

Example: 处理 ping 输出并以热图显示

```sh
ping bing.com | x ping vis --heatmap
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ping --run](/mod/ping/--run.md) | 运行 ping 命令并以图形化显示结果 |
| [x ping vis](/mod/ping/vis.md) | 对输入的 ping 命令结果进行图形化处理 |
| [x ping --](/mod/ping/--.md) | 直接运行 ping 命令 |
