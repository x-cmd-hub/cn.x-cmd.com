---
url: /mod/wkp/cookbook-1.md
---

# x wkp - Wikipedia 搜索与信息提取

`x wkp` 模块提供了一套便捷的命令，用于搜索维基百科并提取信息。它支持多种搜索方式和输出格式，并允许自定义代理和API端点。

## 初始化配置

首次使用前，建议使用 `init` 命令进行交互式初始化配置：

```bash
x wkp init
```

该命令将引导你设置网络代理（可选）和API端点（可选）。你也可以使用 `--cfg` 命令手动配置：

```bash
# 设置代理
x wkp --cfg proxy=http://your_proxy:port

# 设置API端点 (可选)
x wkp --cfg endpoint=https://your_api_endpoint
```

查看当前会话配置：

```bash
x wkp --cfg cat
```

清除当前会话配置，恢复默认值：

```bash
x wkp --cfg clear
```

## 搜索维基百科页面

使用 `search` 命令根据标题搜索维基百科页面：

```bash
x wkp search OpenAI
```

该命令默认以文本格式输出搜索结果。你可以使用 `-j` 或 `-y` 参数分别以 JSON 或 YAML 格式输出：

```bash
# JSON 格式输出
x wkp search -j OpenAI

# YAML 格式输出
x wkp search -y OpenAI

# CSV 格式输出
x wkp search --csv OpenAI

# 使用交互式UI查看
x wkp search --app OpenAI
```

## 获取页面摘录

使用 `extract` 命令获取指定维基百科页面的摘录：

```bash
x wkp extract OpenAI
```

同样，你可以使用 `-j` 或 `-y` 参数更改输出格式：

```bash
# JSON 格式输出
x wkp extract -j OpenAI

# YAML 格式输出
x wkp extract -y OpenAI
```

## 获取搜索建议

使用 `suggest` 命令获取维基百科的搜索建议：

```bash
x wkp suggest OpenAI
```

## 使用 DuckDuckGo 搜索

使用 `ddgo` 命令结合 DuckDuckGo 搜索维基百科：

```bash
x wkp ddgo: OpenAI
```

这将使用 DuckDuckGo 搜索与 "OpenAI" 相关的维基百科信息。

## 打开维基百科页面

使用 `open` 命令在默认浏览器中打开搜索到的维基百科页面：

```bash
x wkp open OpenAI
```

## 快速搜索并提取

使用 `hop` 命令快速搜索页面标题并输出第一个结果的摘录：

```bash
x wkp hop OpenAI
```

## 会话默认值管理

使用 `--cur` 命令管理当前会话的默认值：

```bash
# 设置代理
x wkp --cur set proxy=http://your_proxy:port

# 设置API端点 (可选)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
x wkp 支持多种输出格式，包括文本、JSON、YAML、CSV 和交互式 UI
:::

## 总结

`x wkp` 模块提供了一个强大的工具集，用于与维基百科交互。通过灵活的命令和配置选项，你可以轻松地搜索、提取和浏览维基百科信息。  请访问我们的主页了解更多信息：[https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
