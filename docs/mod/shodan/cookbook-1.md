---
url: /mod/shodan/cookbook-1.md
---

# x shodan - Shodan 命令行接口

`x shodan` 是一个基于 `x-cmd` 的 Shodan 命令行接口，它允许你方便地使用 Shodan API 来搜索和分析网络信息。  它主要使用 posix shell, awk 和 curl 来实现。

## 初始化配置和 API 密钥

在开始使用 `x shodan` 之前，你需要一个 Shodan API 密钥。 你可以在 [Shodan 官网](https://account.shodan.io/) 获取你的 API 密钥。

获取密钥后，你可以通过两种方式进行初始化配置：

**方法一：交互式初始化**

运行 `x shodan init` 命令，程序会引导你输入 API 密钥并将其保存到本地配置文件中。

```bash
x shodan init
```

**方法二：命令行配置**

使用 `--cfg` 参数直接指定 API 密钥：

```bash
x shodan --cfg key=<你的 API 密钥>
```

你也可以使用 `--cfg` 参数配置代理：

```bash
x shodan --cfg proxy=<你的代理地址>
```

查看当前配置：

```bash
x shodan --cfg cat
```

## 主要功能

`x shodan` 提供了丰富的功能，涵盖了 Shodan API 的大部分功能，包括但不限于：

### 搜索主机信息

使用 `host` 命令搜索主机信息，你可以指定各种搜索条件：

```bash
x shodan host <搜索关键词>
```

例如，搜索所有开放 22 端口的主机：

```bash
x shodan host port:22
```

使用 `--|search` 命令作为 `x shodan host search` 的简写：

```bash
x shodan --|search port:22
```

你可以使用 `--facet` 参数指定需要获取摘要信息的属性：

```bash
x shodan --|search --facet country,os port:22
```

列出所有搜索维度：

```bash
x shodan --|search facet
```

列出所有搜索时可过滤的选项：

```bash
x shodan --|search filter
```

### 获取当前 IP 地址

使用 `ip` 或 `myip` 命令获取当前主机的外部 IP 地址：

```bash
x shodan ip
```

### 查询网络数据库 (InternetDB)

使用 `idb` 或 `internetdb` 命令查询 Shodan 网络数据库中给定 IP 地址的信息：

```bash
x shodan idb <IP 地址>  # 例如：x shodan idb 8.8.8.8
```

如果不提供 IP 地址，程序将自动使用 `x shodan ip` 获取当前主机的外部 IP 并进行查询。

### DNS 查询

使用 `dns` 命令查询域名对应的 IP 地址：

```bash
x shodan dns res <域名>  # 例如：x shodan dns res google.com
```

### 使用 DuckDuckGo 搜索 Shodan

`x shodan` 提供了两个快捷命令，使用 DuckDuckGo 搜索 Shodan 官网信息：

- `x shodan :|ddgo <关键词>`: 在 Shodan 官网搜索相关信息。
- `x shodan ::|ddai <关键词>`: 使用 DuckDuckGo 和 AI 模块总结 Shodan 软件的相关内容列表。

### 其他功能

`x shodan` 还提供了许多其他功能，例如：

::::ul
:::li 扫描管理 (scan)
创建、管理和查看 Shodan 扫描任务
:::

:::li 网络警报管理 (alert)
创建、管理和查看网络警报
:::

:::li 趋势分析 (trend)
查看 Shodan 历史结果的逐月分析
:::

:::li CVE 检查 (cve)
检查特定产品是否存在漏洞
:::

:::li CPE 查询 (cpe)
检索基于指定产品的 CPE 2.3 字典
:::

:::li 地理位置信息 (geo)
从不同地理位置进行 ping 或 DNS 查询
:::

:::li 查询搜索 (query)
进行高级搜索查询
:::

:::li 账户管理 (account management)
查看账户状态、配置代理等
:::
::::

## 更多信息

更多详细的使用方法和示例，请参考 `x shodan --help` 命令或访问 [x-cmd 文档](https://x-cmd.com/) (待补充)。

::: warning
请注意，使用 Shodan API 需要遵守其使用条款和规范
:::
