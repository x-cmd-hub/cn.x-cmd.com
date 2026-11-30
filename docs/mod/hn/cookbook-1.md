---
url: /mod/hn/cookbook-1.md
---

# x hn - 命令行 Hacker News 浏览器

`x hn` 模块提供了一个强大的命令行界面，用于浏览 Hacker News (HN) 网站上的新闻和信息。它允许你以交互式表格的方式查看 HN 的各种帖子，并提供便捷的链接打开和数据查看功能。

## 快速上手

默认情况下，`x hn` 显示 HN 的热门帖子 (top posts)：

```bash
x hn
```

你可以通过以下命令查看其他类型的帖子：

::::ul
:::li 最新帖子 (new posts)
`x hn new`
:::

:::li 最佳帖子 (best posts)
`x hn best`
:::

:::li 提问帖子 (ask posts)
`x hn ask`
:::

:::li 展示帖子 (show posts)
`x hn show`
:::

:::li 招聘帖子 (job posts)
`x hn job`
:::
::::

## 查看帖子详情

使用 `item` 子命令查看指定帖子的内容：

```bash
x hn item <item_id>
```

`<item_id>` 为帖子的 ID 号。  你可以通过以下选项自定义输出格式：

::::ul
:::li `--browse`
打开 HN 文章的评论页面
:::

:::li `--link`
打开 HN 文章链接页面 (如果存在)
:::

:::li `--reader`
使用 jina reader 获取 HN 文章链接页面的信息
:::

:::li `--preview`
使用预览样式显示
:::

:::li `--csv`
使用 CSV 样式显示
:::

:::li `--json`
使用 JSON 样式显示
:::
::::

例如，查看 ID 为 12345 的帖子的评论页面：

```bash
x hn item 12345 --browse
```

## 查看用户信息

使用 `user` 子命令查看 HN 用户的信息：

```bash
x hn user <user_id>
```

`<user_id>` 为用户的 ID 号。  同样，你可以使用 `--app` (默认，人类可读格式), `--csv`, `--json`  选项自定义输出格式。

## 计算用户的 h-index

使用 `hi` 或 `hidx` 子命令计算用户的 h-index：

```bash
x hn hi <user_id>
```

`<user_id>` 为用户的 ID 号。

## 配置管理

`x hn` 提供了灵活的配置管理功能：

::::ul
:::li `init`
使用交互式模式初始化配置
:::

:::li `cfg`
管理配置项，例如数据存储时间、数据位置和代理等信息。可以使用 `cfg set` 设置配置，`cfg cat` 查看当前配置。`cfg clear` 清除当前会话设置并恢复默认值
:::
::::

## 使用 DuckDuckGo 搜索

`x hn` 集成了 DuckDuckGo 搜索功能，方便你在 HN 网站上搜索信息：

::::ul
:::li `x hn : <关键词>`
使用 DuckDuckGo 在 Hacker News 网站搜索相关信息
:::

:::li `x hn :: <关键词>`
使用 DuckDuckGo 和 AI，在 Hacker News 中搜索相关的信息
:::
::::

## 其他功能

* **分页显示:**  `x hn` 支持分页显示大量帖子，方便浏览。
* **翻译:**  结合其他工具，例如 `@zh` (简体中文翻译)，可以方便地翻译 HN 帖子内容。
* **数据范围:**  你可以指定查看帖子的范围，例如 `x hn top 11,20` 查看 top 帖子中的第 11 到 20 条。

## 示例

::::ul
:::li 查看 HN 最佳帖子并使用预览样式显示
`x hn best --preview`
:::

:::li 查看 HN top 帖子第 11 到 20 条，以 JSON 格式输出
`x hn top --json 11,20`
:::

:::li 在 Hacker News 中搜索 "nodejs" 相关的信息
`x hn : nodejs`
:::

:::li 在 Hacker News 中搜索 "llama3" 相关的信息，并使用 AI 对结果进行辅助
`x hn :: llama3`
:::

:::li 翻译 HN 最佳帖子的预览样式内容 (需要安装相应的翻译工具)
`x hn best --preview | @zh`
:::
::::

希望这份文档能帮助你更好地使用 `x hn` 模块。  更多信息请访问 [https://x-cmd.com](https://x-cmd.com)
