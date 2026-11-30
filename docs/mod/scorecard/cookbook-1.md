---
url: /mod/scorecard/cookbook-1.md
---

# x scorecard - OpenSSF Scorecard 安全评估

OpenSSF Scorecard 是一个由开源安全基金会 (OpenSSF) 开发的项目，它自动化评估开源项目的安全性以及最佳实践合规性。`x scorecard` 模块将 scorecard.dev API 服务封装成更简单的命令，方便开发者和用户使用 Scorecard 识别潜在的安全风险。

## 获取帮助

运行 `x scorecard help` 命令可以获取所有可用的子命令和选项的帮助信息。

## 查看项目安全评分 (info/i)

使用 `info` 或 `i` 子命令查看指定开源项目的 OpenSSF Scorecard 评分。  你可以指定项目的地址，例如 GitHub 仓库地址。

```bash
x scorecard info github.com/ossf/scorecard
```

该命令会显示项目的评分结果。 你还可以使用 `--json`, `--yaml`, `--csv` 参数指定输出格式：

```bash
x scorecard info --json github.com/ossf/scorecard  # JSON 格式输出
x scorecard info --yaml github.com/ossf/scorecard  # YAML 格式输出
x scorecard info --csv github.com/ossf/scorecard   # CSV 格式输出
```

## 搜索支持的项目 (search/s)

使用 `search` 或 `s` 子命令搜索 OpenSSF Scorecard 支持的开源项目。 你可以提供关键词进行搜索：

```bash
x scorecard search kubernetes
```

## 打开项目报告 (open)

使用 `open` 子命令打开指定项目的 OpenSSF Scorecard 报告：

```bash
x scorecard open github.com/ossf/scorecard
```

这将打开项目的 Scorecard 报告页面 (如果你的系统配置了默认浏览器)。

## 更新本地索引 (update)

`update` 子命令用于更新本地 Scorecard 索引数据，确保你拥有最新的项目信息：

```bash
x scorecard update
```

## 示例

::::ul
:::li 显示项目的 OpenSSF Scorecard
`x scorecard info github.com/ossf/scorecard`
:::

:::li 搜索包含 "kubernetes" 关键词的项目
`x scorecard search kubernetes`
:::

:::li 打开项目的 OpenSSF Scorecard 报告
`x scorecard open github.com/ossf/scorecard`
:::
::::

::: tip
OpenSSF Scorecard 可以帮助您评估开源项目的安全性
:::

## 更多信息

请访问 [https://x-cmd.com](https://x-cmd.com) 获取更多信息。
