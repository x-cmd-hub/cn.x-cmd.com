---
url: /mod/se/cookbook-1.md
---

# x se - Stack Exchange 搜索工具

`x se` 模块是一个强大的命令行工具，用于高效地搜索和浏览 Stack Exchange 网络上的问题和答案。它支持多种搜索方式，并提供多种输出格式，方便用户快速找到所需信息。

## 初始化配置 (无需配置)

`x se` 模块无需任何初始化配置即可直接使用。

## 搜索问题

使用 `search` 或 `s` 命令可以搜索符合特定条件的问题。

```bash
x se search "how to use jq"
```

此命令将在 Stack Exchange 网络上搜索包含 "how to use jq" 的问题。

你可以使用 `-j` 或 `--json` 参数以 JSON 格式输出结果，使用 `-c` 或 `--csv` 参数以 CSV 格式输出结果，使用 `--app` 参数以交互式 UI 查看结果。

```bash
x se search -j "how to use jq"  # JSON 输出
x se search -c "how to use jq"  # CSV 输出
x se search --app "how to use jq" # 交互式 UI
```

## 指定网站搜索

你可以通过在搜索命令后添加网站缩写来指定在哪个 Stack Exchange 网站上搜索。例如，在 Ask Ubuntu 上搜索 "how to use jq"：

```bash
x se :au search "how to use jq"
```

要查看所有支持的网站缩写，可以使用 `x se site ls` 命令。  你也可以使用 `x se site domain <缩写>` 来查看某个缩写的完整域名。

## 获取问题答案

使用 `question` 或 `q` 命令可以获取指定问题的答案。你需要提供问题的 ID。

```bash
x se question 75261408
```

此命令将获取 ID 为 75261408 的问题的答案。  同样地，你可以使用 `-j`, `-c`, `--app` 参数来控制输出格式和查看方式。  `--showall` 参数可以显示问题的所有答案，而非仅显示被接受的答案。

```bash
x se question --app 75261408 # 交互式查看答案
x se question --showall 75261408 # 查看所有答案
```

## 获取指定答案

使用 `answer` 或 `a` 命令可以获取指定答案的详细信息。你需要提供答案的 ID。

```bash
x se answer <answer_id>
```

## 使用 DuckDuckGo 搜索

`x se ddgo` 命令允许你使用 DuckDuckGo 在 Stack Exchange 网站上搜索信息。  你需要提供网站缩写和搜索内容。

```bash
x se ddgo :stackoverflow "how to use python"
```

此命令将在 Stack Overflow 上使用 DuckDuckGo 搜索 "how to use python"。

::: tip
x se 支持多种输出格式，包括 JSON、CSV 和交互式 UI
:::

## 总结

`x se` 模块提供了一个简单易用的命令行接口，用于高效地搜索和浏览 Stack Exchange 网络。 通过灵活的搜索选项和多种输出格式，它可以满足不同用户的需求。  请访问 [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se) 获取更多信息。
