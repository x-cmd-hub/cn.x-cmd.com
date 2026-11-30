---
url: /mod/claude/deepseek.md
---
# x claude deepseek

启动 claude-code 并接入 DeepSeek 模型


::: tip
使用 `x deepseek --cfg apikey="<your api key>"` 来配置 API key，以便 claude-code 能正常访问 DeepSeek 模型
:::


## 例子

交互配置 deepseek 的 API key，该配置会被用于 claude 模块，同时也会被应用于 deepseek、codex 等 LLM 应用模块

```sh
x deepseek init
```

一句命令直接配置 deepseek 的 API key，该配置会被用于 claude 模块，同时也会被应用于 deepseek、codex 等 LLM 应用模块

```sh
x deepseek --cfg apikey="<your api key>"
```

启动 claude-code 并接入 DeepSeek 模型

```sh
x claude ds
```

## 使用

```sh
x claude deepseek|ds
```