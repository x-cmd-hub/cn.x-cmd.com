---
url: /mod/smart/cookbook-1.md
---

# x smart - 你的终端磁盘健康助手

磁盘健康是保障数据安全和系统稳定运行的关键。`smartctl` 是一个强大的命令行工具，用于监控和报告硬盘驱动器（HDD）和固态硬盘（SSD）的 SMART（自监控，分析和报告技术）数据。然而，直接使用 `smartctl` 需要手动安装、记住复杂的命令参数，并且需要指定设备路径，这对于不熟悉 Linux/Unix 系统的用户来说可能有些门槛。

`x smart` 正是为了解决这些痛点而生。它是一款面向所有用户的终端磁盘健康工具，致力于在你的命令行中提供便捷，直观的磁盘健康检查体验。借助 `x smart`，你无需安装 `smartctl`，也无需记住设备路径，即可快速查看磁盘的 SMART 信息。

::: warning
smartctl 命令需要以 root 权限运行，从而允许访问磁盘的 SMART 数据。如果你是 Linux 用户，x smart 会自动调用 sudo 模块来运行命令，无需手动加上 sudo 前缀
:::

## 快速上手：交互式磁盘概览

`x smart` 最常用也是最直观的用法是直接运行命令，它会以交互模式列出本地磁盘设备，方便你选择要检查的磁盘。

```sh
# 等同于 x smart --app
x smart
```

![smart_app](/image/mod/smart.1.webp)

该命令会列出所有可用的磁盘设备，并提示你选择要检查的磁盘。选择后，将会显示该磁盘的详细 SMART 信息。

## 查看指定磁盘的 SMART 信息

如果你想了解特定磁盘的详细信息，只需在 `x smart` 后面加上 `-a` 参数和设备路径：

```sh
x smart -a /dev/sda  # Linux
x smart -a c:        # Windows
```

![smart_a](/image/mod/smart.2.webp)

这条命令会输出指定磁盘的详细 SMART 信息，与交互模式中选择磁盘后的输出相同。这对于脚本自动化或快速检查特定磁盘非常有用。常见的设备路径包括 Linux 上的 `/dev/sda`、`/dev/nvme0n1`，以及 macOS 上的 `/dev/disk0` 等。

## 结合 AI 智能分析磁盘健康

`x smart` 的强大之处不仅在于获取原始数据，更在于能够与 `x-cmd` 的 AI 模块（如 `@gemini`）无缝结合，对磁盘健康数据进行智能分析和报告。

### 生成磁盘健康报告

你可以将 `x smart` 的输出直接管道（`|`）给 "@gemini" 模块，让 AI 帮你生成一份专业的磁盘健康报告。

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

![smart_gemini_report](/image/mod/smart.3.webp)

这条命令会将 `/dev/disk0` 的 SMART 数据作为输入，`@gemini` 会根据这些数据分析磁盘的健康状况，并生成一份易于理解的报告，指出潜在问题和建议。

### 交互式讨论磁盘状态

如果你想更深入地了解磁盘的某个指标，或者对报告有疑问，可以直接与 AI 进行交互式对话。

```sh
x smart -a /dev/disk0 | @gemini
```

运行此命令后，`@gemini` 会启动一个交互式会话，并预加载了磁盘的 SMART 数据。你可以直接向 AI 提问，例如"这个磁盘的健康状况如何？"、`Reallocated_Sector_Ct` 属性代表什么？"或者"我应该担心 `Current_Pending_Sector` 吗？"，AI 会根据数据给出专业的解答。

## 搜索 `smartmontools.com` 官方文档

当你在查看 SMART 数据时遇到不熟悉的属性或错误代码，或者想了解更多关于 `smartctl` 的信息时，`x smart` 提供了便捷的官方文档搜索功能。

```sh
x smart : disk health
```

这条命令会使用 DuckDuckGo 在 `smartmontools.com` 网站上搜索关于"disk health"的内容，并以交互式表格的形式展示搜索结果。你可以轻松地浏览搜索结果，找到你需要的官方资料。

::: tip
x smart 可以与 AI 模块结合，自动分析磁盘健康状况
:::

## 更多信息

请访问我们的主页以获取更多信息： https://x-cmd.com/mod/smart
