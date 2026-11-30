---
url: /mod/kev/cookbook-1.md
---

# x kev - 已知被利用漏洞 (KEV) 清单查询工具

## 简介

`x kev` 模块是一个命令行工具，用于查询已知被利用漏洞 (Known Exploited Vulnerabilities, KEV) 清单。该工具提供两种主要功能：列举所有 KEV 漏洞以及列举前 N 个 KEV 漏洞。

## 使用方法

`x kev` 模块支持以下子命令：

### `ls` 命令

列举 KEV 清单中的所有漏洞。

```bash
x kev ls
```

该命令将输出 KEV 清单中的所有漏洞信息。

### `top` 命令

列举 KEV 清单中前 N 个漏洞。

```bash
x kev top <number>
```

其中 `<number>` 表示要列出的漏洞数量。例如，要列出前 100 个漏洞，可以使用以下命令：

```bash
x kev top 100
```

该命令将输出 KEV 清单中前 N 个漏洞的信息。

## 使用示例

以下是一些 `x kev` 模块的使用示例：

::::ul
:::li 列举所有 KEV 漏洞
```bash
x kev ls
```
该命令将列出 KEV 清单中的所有漏洞。
:::

:::li 列举前 100 个 KEV 漏洞
```bash
x kev top 100
```
该命令将列出 KEV 清单中影响最大的前 100 个漏洞。
:::
::::

::: tip
KEV 清单来自 CISA（美国网络安全和基础设施安全局），包含了已被确认在野利用的漏洞信息
:::

## 更多信息

请访问我们的主页 [https://x-cmd.com](https://x-cmd.com) 获取更多信息。
