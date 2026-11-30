---
url: /mod/claude/minimax.md
---
# x claude minimax

启动 claude-code 并接入 MiniMax 模型


::: tip
使用 `x minimax --cfg apikey="<your api key>"` 来配置 API key，以便 claude-code 能正常访问 MiniMax 模型
:::


## 例子

交互配置 MiniMax 的 API key，该配置会被用于 claude 模块，同时也会被应用于 codex 等 LLM 应用模块

```sh
x minimax init
```

一句命令直接配置 MiniMax 的 API key，该配置会被用于 claude 模块，同时也会被应用于 codex 等 LLM 应用模块

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

启动 claude-code 并接入 MiniMax 模型

```sh
x claude mm
```

## 使用

```sh
x claude minimax|mm
```