---
url: /mod/shodan.md
---
# x shodan

Shodan 命令行接口由 x-cmd 驱动，主要使用 posix shell, awk 和 curl 来实现。


::: tip
- Shodan 私人令牌获取: https://account.shodan.io/
- 交互环境中可使用 `x shodan init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x shodan --cfg key=<apikey>` 添加私人令牌
:::


## 例子

爬取IP地址为 8.8.8.8 和 1.1.1.1 的 53/dns-udp 和 443/https 端口信息

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

查找提供的主机名为 google.com 和 facebook.com 的IP地址

```sh
x shodan dns res google.com facebook.com
```

下载主机端口为 22 的信息

```sh
x shodan host download port:22
```

用浏览器打开 shodan 的网页并搜索 8.8.8.8:22 相关信息

```sh
x shodan open 8.8.8.8:22
```

使用 Shodan 爬取 443 端口和 https 协议的互联网

```sh
x shodan scan add --protocol https --port 443
```

用浏览器打开 shodan 的网页并搜索 8.8.8.8:22 相关信息

```sh
x shodan open 8.8.8.8:22
```

使用Shodan搜索baidu.com，并且通过"80"这个facet（维度）来过滤结果。

```sh
x shodan search --facet 80 baidu.com
```

查找提供的主机名为 google.com 和 facebook.com 的IP地址

```sh
x shodan dns res google.com facebook.com
```

从多个地理位置对 8.8.8.8,4.4.4.4 目标主机的 ping 查询

```sh
x shodan geo geoping 8.8.8.8,4.4.4.4
```

从多个地理位置对 google.com 目标主机的 dns 查询

```sh
x shodan geo dns google.com
```

交互式 UI 查看网络警报详细信息

```sh
x shodan alert ls
```

用终端表格展示数据

```sh
x shodan alert trigger ll
```

将指定触发器添加到指定的警报ID:&lt;Alert ID&gt; 中。该触发器将监视目标主机 8.8.8.8 的端口 22。

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

使用Shodan下载一些与苹果公司（Apple）相关的数据(默认是 x_shodan_data.json 文件)

```sh
x shodan download --limit 10 apple
```

从下载的数据中获取主机的端口信息，并将结果以CSV格式输出

```sh
x shodan host csv -f x_shodan_data.json port
```

列出美国上市企业

```sh
x shodan entitydb ls
```

网络数据库中搜索 谷歌公司的信息

```sh
x shodan entitydb search GOOGL
```

获取检索条件是 22 端口的每个月的搜索次数

```sh
x shodan trend search port:22
```

列出可用于获取属性的顶级值分布的维度列表

```sh
x shodan trend facets
```

搜索 80 相关的维度的条件

```sh
x shodan query search 80
```

获取当前 IP

```sh
x shodan ip
```

查看 IP 地址 8.8.8.8 连通性

```sh
x shodan ping 8.8.8.8
```
## 介绍



### 关于 shodan



Shodan 是一个搜索引擎，但它不是用来搜索网页的，而是用来搜索连接到互联网的设备和系统（例如计算机、服务器、路由器、网络摄像头、交通信号灯、智能家居设备等等）。你可以把它想象成互联网的“谷歌”，但它针对的是设备，而不是网站。



以下是 Shodan 的一些关键特性：


- 它揭示了连接设备的信息。 Shodan 可以告诉你设备的位置、IP 地址、运行的操作系统、开放的端口、使用的服务，甚至是谁在运行它。
- 它可以用来发现安全漏洞。 黑客可以使用 Shodan 来寻找配置错误或存在已知漏洞的设备，但安全研究人员和公司也可以使用它来识别和修复他们自己系统中的漏洞。
- 它可以提供对互联网连接趋势的洞察力。 研究人员和企业可以使用 Shodan 来跟踪特定类型的设备的普及程度、它们的位置以及它们是如何使用的。



shodan 官方提供了丰富的 [API](https://developer.shodan.io/api)，以及各语言的 [SDK](https://developer.shodan.io/api/clients)，非常适合二次开发使用。



## 官方提供的、采用 python 实现的 shodan cli



官方提供的 shodan cli 采用 python 实现，用户可以通过 pip 安装，这是官方的[相关安装介绍](https://help.shodan.io/command-line-interface/0-installation)。



x-cmd 也提供了该 pkg，用户只需要 [`x env use shodan` 或者 `x env try shodan`](https://x-cmd.com/pkg/shodan)，即可使用这个 python 版本的 `shodan`；x-cmd 会自行准备并管理所依赖的 python 环境，用户勿需自行安装 python 环境。



### 本模块的 目标 和 优势



本模块是使用 posix shell, awk 和 curl 来实现的 Shodan CLI；轻便（不需要 python，node 等语言运行时），实现透明，易于扩展.



借助 x-cmd 本身丰富的模块/包生态，我们正积极尝试将本模块与其他模块结合，以实现:


- 整合来自 OSV、CVE、CPE、CWE 等数据源
- 生成更丰富、更具交互性的 Shodan 报告
- 利用 LLM 的分析和自动化能力，帮助用户更深入地理解 Shodan 数据
- 等等 ...

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan alert](/mod/shodan/alert.md) | 网络警报管理 |
| [x shodan dns](/mod/shodan/dns.md) | DNS 查看 |
| [x shodan entitydb](/mod/shodan/entitydb.md) | 查询美国上市企业的信息 |
| [x shodan geo](/mod/shodan/geo.md) | 从位于不同地理区域的云服务器发出ping命令或发送DNS请求。 |
| [x shodan trend](/mod/shodan/trend.md) | 查看 Shodan 历史结果的逐月分析 |
| [x shodan host](/mod/shodan/host.md) | 查看和搜索域名信息 |
| [x shodan notifier](/mod/shodan/notifier.md) | 通知管理 |
| [x shodan httpheader](/mod/shodan/httpheader.md) | 获取 shodan api 的请求头信息 |
| [x shodan info](/mod/shodan/info.md) | 查看当前账户的 API 使用信息 |
| [x shodan internetdb](/mod/shodan/internetdb.md) | 在 shodan 的网络数据库中查找给定的 IP 信息 |
| [x shodan ip](/mod/shodan/ip.md) | 获取当前ip |
| [x shodan ping](/mod/shodan/ping.md) | 从多个地理位置运行目标主机的 ping 查询 |
| [x shodan open](/mod/shodan/open.md) | 用浏览器打开 shodan 的网页并搜索相关信息 |
| [x shodan --](/mod/shodan/--.md) | `x shodan host search` 的简写别名 |
| [x shodan count](/mod/shodan/count.md) | `x shodan host count` 的简写别名 |
| [x shodan init](/mod/shodan/init.md) | 初始化 cfg 配置 |
| [x shodan profile](/mod/shodan/profile.md) | 查看当前账户情况 |
| [x shodan stream](/mod/shodan/stream.md) | TODO |
| [x shodan scan](/mod/shodan/scan.md) | 扫描管理 |
| [x shodan cve](/mod/shodan/cve.md) | 检查特定特定产品是否附加了漏洞 |
| [x shodan cpe](/mod/shodan/cpe.md) | 检索基于指定产品的 CPE 2.3 字典 |
| [x shodan query](/mod/shodan/query.md) | 查询搜索 |
| [x shodan ddgo](/mod/shodan/ddgo.md) | 使用 DuckDuckGo 搜索 shodan 网站中的相关的信息 |
| [x shodan ddai](/mod/shodan/ddai.md) | 使用 DuckDuckGo 和 AI 模块总结筛选 shodan 软件的相关内容列表 |
| [x shodan cfg](/mod/shodan/cfg.md) | 配置 cfg |
