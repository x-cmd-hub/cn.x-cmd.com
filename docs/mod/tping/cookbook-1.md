---
url: /mod/tping/cookbook-1.md
---

# x tping - 无需安装 tcping，轻松实现 TCP 端口 ping 测试与图形化展示

`ping` 命令基于 ICMP 协议，无法直接用于 TCP 端口的测试，因此我们可以使用 `x tping`。

`x tping` 提供一种简便的主机 TCP 端口连通性和延迟测试方案，并支持热图、条形图和详细模式三种可视化结果。

## 以热图模式输出 ping 结果

该模式基于延迟时间生成热图，热图颜色越浅，表示延迟越低，反之则表示延迟较高（XXX 表示请求挂起）

以下命令可以快速测试 `bing.com` 的 80 端口连通性，并以热图的形式呈现：

```sh
x tping -m bing.com
```

![x tping -m](/image/mod/tping.1_m.webp)

::: tip
除了热图，输出结果还包括目标主机的 IP 地址、连接次数、平均连接时间等统计信息
:::

## 以详细模式输出 ping 结果

如果你需要输出更为详细的列表数据，可以采用详细模式来输出 ping 结果。

```sh
x tping bing.com
```

![x tping](/image/mod/tping.1.webp)

上述命令以列表形式输出对 `bing.com` 80 端口的 Ping 结果。

除了默认的 80 端口，你还可以在目标主机后添加 `:` 和端口号，以指定要测试的端口。例如：

```sh
x tping bing.com:443
```

## 以条形图模式输出 ping 结果

条形图模式通过条形的高度和颜色来表示延迟时间，延迟越低，条形越高颜色越浅，延迟越高，则相反（X 表示请求挂起）。

```sh
x tping -b bing.com
```

![x tping -b](/image/mod/tping.1_b.webp)

::: info
x tping 支持热图、条形图和详细模式三种可视化输出
:::

---
[更多] 如果想进一步了解 tping 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/tping
