---
url: /mod/buse.md
---
# x buse

browser-use 能让用户通过 AI 使用自然语言使用浏览器，无需编写复杂的代码即可将用户的指令自动转换为浏览器行为。

项目来源：https://github.com/browser-use/browser-use


::: tip 需要拥有至少一个可用的 AI 模型 API Key（如 OpenAI、Gemini、Grok、DeepSeek），并完成 API Key 配置，例如：
- 使用配置命令设置：
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- 或通过环境变量设置：
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## 例子

启动交互式终端 UI，您可以在其中输入自然语言命令来控制浏览器

```sh
x buse
```

使用交互模式初始化 buse 模块配置

```sh
x buse --init
```

直接执行单个任务，不进入交互模式

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

指定使用 GPT 模型

```sh
x buse --model gpt-5-mini
```

## 使用

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--model` |  | 指定要使用的模型（如 gpt-4o、gemini-2.0-flash） |
| `--window-width` |  | 设置浏览器窗口宽度 |
| `--window-height` |  | 设置浏览器窗口高度 |
| `--user-data-dir` |  | 指定 Chrome 本地用户数据目录 |
| `--profile-directory` |  | 指定用户数据目录下的具体配置文件 |
| `--cdp-url` |  | 使用 CDP 连接现有 Chrome 实例 |
| `--prompt`, `-p` |  | 使用 prompt 参数直接运行命令 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--debug` | 启用详细的启动日志 |
| `--headless` | 使用无头模式运行浏览器 |
| `--mcp` | 以 MCP 模式运行（通过 stdin/stdout 暴露 JSON RPC） |
| `--version` | 显示 browser-use 的版本信息 |
| `--install` | 安装 browser-use、Chromium 浏览器及其系统依赖项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x buse init](/mod/buse/init.md) | 使用交互模式初始化 buse 模块配置 |
| [x buse cfg](/mod/buse/cfg.md) | 管理与 buse 模块相关的配置文件和偏好设置 |
| [x buse cur](/mod/buse/cur.md) | 管理 buse 模块的当前会话默认值 |
