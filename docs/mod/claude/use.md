---
url: /mod/claude/use.md
---
# x claude use

配置 claude-code 使用指定的第三方模型提供商


::: tip 使用 `use` 命令可以将 claude-code 切换到第三方模型提供商（如 DeepSeek、Kimi 等）。
该命令会修改 ~/.claude/settings.json 文件，设置相应的环境变量。

支持的提供商：ds/deepseek、kimi、mm/minimax、mt/mthreads、glm/zhipu、sili、openrouter、doubao、ali、baidu、tencent、custom/other



场景选择：
- 如果你需要即调即用不同模型，可以使用 `x claude mm`（MiniMax）、`x claude glm`（智谱）、`x claude or`（OpenRouter）等命令，这些命令会从对应模块获取 API Key 直接运行 claude-code
- 如果你希望 claude 命令永久使用特定厂商模型（例如希望每次运行 `claude` 直接使用智谱 glm），则使用 `x claude use glm`，这会将配置写入 ~/.claude/settings.json
- 如果你只想在当前项目使用特定厂商，可使用 `x claude use --project glm`，这会将配置写入当前项目的 .claude/settings.local.json
:::


## 例子

配置 claude-code 使用 DeepSeek V4 模型（全局）

```sh
x claude use ds
```

在当前项目使用智谱 glm 模型（仅影响当前项目）

```sh
x claude use --project glm
```

在当前项目使用 MiniMax 模型（仅影响当前项目）

```sh
x claude use --project mm
```

配置 claude-code 使用 Xiaomi Token Plan 套餐

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

配置 claude-code 使用本地 ollama 服务的 gpt-oss:20b 模型

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## 使用

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型提供商名称<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | 自定义 API 端点 URL |
| `#3` | API 密钥 |
| `#4` | 模型名称 |
| `#5` | Fast 模型名称（可选，默认为模型名称） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--project`, `-p` | 将配置写入项目级 settings.local.json（.claude/settings.local.json）而非全局配置 |
