---
url: /mod/dns/cookbook-1.md
---

# x dns - 域名系统 (DNS) 管理器

`x dns` 模块提供了一套便捷的命令行工具，用于管理您的域名系统 (DNS) 配置信息。您可以通过简单的命令查看当前 DNS 配置、列出可用的 DNS 地址以及刷新 DNS 缓存。

## 查看当前 DNS 配置信息

使用 `x dns` 或 `x dns current` 命令可以快速查看当前系统的 DNS 配置信息：

```bash
x dns
```

或者

```bash
x dns current
```

该命令会显示当前系统正在使用的 DNS 服务器地址等信息。


## 列举可用的 DNS 地址

使用 `x dns ls` 命令可以列出系统中所有可用的 DNS 地址：

```bash
x dns ls
```

该命令默认以表格显示结果。您可以使用以下参数以不同的格式输出结果：

:::::ul
::::li `--json`: 以 JSON 格式输出结果。
::::
::::li `--yml`: 以 YAML 格式输出结果。
::::
::::li `--csv`: 以 CSV 格式输出结果。

例如，要以 JSON 格式输出结果：

```bash
x dns ls --json
```

::: tip
使用 `--json` 参数可以方便地在脚本中处理结果。
:::
::::
:::::

## 刷新 DNS 缓存

使用 `x dns refresh` 命令可以刷新系统 DNS 缓存：

```bash
x dns refresh
```

此操作可以确保您的系统使用最新的 DNS 记录。


##  设置 DNS 配置信息 (TODO)

目前 `x dns set` 命令尚在开发中，未来版本将支持设置 DNS 配置信息的功能。


##  更多信息

请访问我们的主页以获取更多信息：[https://x-cmd.com](https://x-cmd.com)


## 示例

以下是一些 `x dns` 命令的示例及其输出结果 (输出结果可能因系统而异):

**(假设系统当前使用 8.8.8.8 和 8.8.4.4 作为 DNS 服务器)**

**`x dns` 或 `x dns current`:**

```
Current DNS Servers:
  8.8.8.8
  8.8.4.4
```

**`x dns ls`:**

```
+-----------------+-----------------+
| Name            | Address          |
+-----------------+-----------------+
| Google Public DNS | 8.8.8.8         |
| Google Public DNS | 8.8.4.4         |
| ...             | ...              |
+-----------------+-----------------+
```

**`x dns ls --json`:**

```json
[
  {
    "Name": "Google Public DNS",
    "Address": "8.8.8.8"
  },
  {
    "Name": "Google Public DNS",
    "Address": "8.8.4.4"
  },
  // ...
]
```


**(注意：以上示例输出仅供参考，实际输出可能因您的系统配置而异。)**
