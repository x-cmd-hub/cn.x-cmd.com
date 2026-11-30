---
url: /mod/claude/openrouter.md
---
# x claude openrouter

启动 claude-code 并通过 OpenRouter 接入 AI 模型


::: tip
使用 `x openrouter --cfg apikey="<your api key>"` 来配置 API key，以便 claude-code 能通过 OpenRouter 正常访问 AI 模型
:::


## 例子

交互配置 openrouter 的 API key，该配置会被用于 claude 模块，同时也会被应用于 openrouter、codex 等 LLM 应用模块

```sh
x openrouter init
```

一句命令直接配置 openrouter 的 API key，该配置会被用于 claude 模块，同时也会被应用于 openrouter、codex 等 LLM 应用模块

```sh
x openrouter --cfg apikey="<your api key>"
```

启动 claude-code 并通过 OpenRouter 接入 AI 模型

```sh
x claude or
```

## 使用

```sh
x claude openrouter|or
```