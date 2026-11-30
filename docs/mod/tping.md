---
url: /mod/tping.md
---
# x tping

该模块基于 TCP 协议，使用 curl 实现本地计算机到目标主机和端口的简单明文 TCP 连接。


::: tip 为了解决 curl v8.4 之前的版本和 windows 上的 curl.exe，在获取目标主机数据时需要用户手动断开 TCP 连接的问题，使用 'x cosmo curl' 来调用 cosmo 的 curl 二进制。
关于 cosmo，可以使用 'x cosmo -h' 查看相关信息。
:::


## 例子

使用默认模式（详细模式、80 端口）输出 ping 的结果

```sh
x tping bing.com
```

以热图形式显示 ping 的结果

```sh
x tping --heatmap bing.com
```

以条形图模式显示 ping 的结果

```sh
x tping --bar bing.com:80
```

ping 10 次后停止（限制 ping 次数）

```sh
x tping -n 10 bing.com
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tping run](/mod/tping/run.md) | 发送 TCP 连接 |
