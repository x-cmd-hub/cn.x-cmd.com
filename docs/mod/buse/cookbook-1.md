---
url: /mod/buse/cookbook-1.md
---

# 用自然语言操控浏览器

`x buse` 是一个为 [browser-use](https://github.com/browser-use/browser-use) 项目打造的增强模块，它结合 AI 和命令行，让你**只需一句自然语言指令，就能驱动浏览器完成任务**，比如打开网页、搜索内容、截图页面、填写表单，甚至导航点击按钮等。

::: tip
首次使用建议运行 `x buse --init` 配置默认模型和选项
:::

## 准备工作

使用 `x buse` 前，你需要确保几个基本条件：

::::ul
:::li 安装 `browser-use` 及其相关依赖项
包括 Python、playwright Chrome 浏览器等。如果本地没有 `browser-use`，`x buse` 会帮你自动安装。
:::

:::li 拥有 AI 模型 API Key
至少一个可用的 AI 模型 API Key（如 OpenAI、Gemini、Grok、DeepSeek）。
:::
::::

## 基础用法

### 启动交互式控制台

```bash
x buse
```

进入一个交互式 TUI 界面，直接输入自然语言指令控制浏览器，例如"打开 OpenAI 的官网并截图保存"，该指令将由 AI 模型解析，并通过 CDP 驱动 Chrome 完成点击、截图等动作。

### 使用 `--init` 初始化配置

首次使用建议执行：

```bash
x buse --init
```

该命令将引导你配置默认模型、是否使用无头模式（headless）、是否启用 MCP 模式。配置后会保存到 `x-cmd` 的配置系统中，以供后续使用。

### 指定 AI 模型运行任务

```bash
x buse --model gpt-4o
```

如果未显式指定模型，系统会从配置中读取模型配置，或默认使用 `gemini-2.0-flash`。

你也可以通过 `--model` 传入其他模型名（前提是你配置好了对应的 API 密钥）：

::::ul
:::li `gpt-4o`
OpenAI 模型
:::

:::li `gemini-pro` / `gemini-2.0-flash`
Google 模型
:::

:::li `deepseek-coder`
DeepSeek 模型
:::
::::

## 直接运行单个任务（prompt 模式）

你可以跳过交互界面，直接在命令行中写下任务指令：

```bash
x buse -p "搜索 'Python 装饰器的用法' 并截图第一页搜索结果"
```

这将自动：

::::ol
:::li 启动浏览器
:::

:::li 执行搜索
:::

:::li 找到并截图搜索结果
:::

:::li 保存文件到本地目录
:::
::::

## 进阶功能

### 使用无头模式运行浏览器

使用浏览器无头模式：

```bash
x buse --headless
```

::: tip
无头模式适合自动化任务、CI 环境或服务器执行脚本
:::

### 使用 MCP 模式进行系统集成

MCP（Machine Command Protocol）模式通过标准输入/输出（stdin/stdout）暴露 JSON-RPC 接口。

这使得 `x buse` 可以嵌入到更大的系统中，比如：

::::ul
:::li 与后台服务集成
:::

:::li 接入 Web 控制面板
:::

:::li 嵌入到 VS Code 插件或 GUI 前端中
:::
::::

启动 MCP 模式：

```bash
x buse --mcp
```

你可以从 stdin 发送标准的 JSON-RPC 请求，如：

```json
{
  "method": "run",
  "params": {
    "prompt": "打开 GitHub 并截图"
  }
}
```

### 自定义浏览器参数

你可以自定义浏览器窗口大小、用户配置目录等选项：

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

或者连接你已有的 Chrome 实例（需开启调试端口）：

```bash
x buse --cdp-url http://localhost:9222
```

## 结合 shell 脚本自动化操作

通过 `x buse -p` 的形式，你可以轻松将其嵌入到 bash 脚本中：

```bash
#!/bin/bash

keyword="$1"

x buse -p "搜索 $keyword 并截图第一条结果"
```

保存为 `screenshot.sh` 后运行：

```bash
chmod +x screenshot.sh
./screenshot.sh "linux 命令速查表"
```

## 配置管理与模型 API 密钥

你可以为每个模型分别设置 API key：

```bash
x openai --cur set apikey=sk-xxx
x gemini --cur set apikey=xxx
x grok --cur set apikey=xxx
x deepseek --cur set apikey=xxx
```

查看当前设置：

```bash
x buse --cur
```

修改默认模型：

```bash
x buse --cfg set model=gpt-4o
```

## 常见问题与排查

::::ul
:::li 提示缺少 API Key？
确认你是否设置了 `OPENAI_API_KEY` 等环境变量，或者通过 `x xxx --cfg set apikey` 设置了密钥。
:::

:::li 无法截图、点击？
有可能是网页加载不完整，或 CDP 调用失败。可以尝试在非 headless 模式下运行观察：

```bash
x buse --headless
```
:::
::::

