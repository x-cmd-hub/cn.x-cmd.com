---
url: /mod/codex/minimax.md
---
# x codex minimax

启动 codex 并接入 MiniMax 模型


::: tip
默认会使用 `x minimax` 模块配置模型和 API Key，你可以通过运行 `x minimax init` 命令切换模型或重新配置 API Key
:::

::: tip
通过 MiniMax Token Plan 的 Responses 协议端点接入，需在 MiniMax 开放平台开通 Token Plan 并获取 API Key
:::


## 例子

交互配置 MiniMax 的 API key，该配置会被用于 codex 模块，同时也会被应用于 minimax、claude 等 LLM 应用模块

```sh
x minimax init
```

一句命令直接配置 MiniMax 的 API key，该配置会被用于 codex 模块，同时也会被应用于 minimax、claude 等 LLM 应用模块

```sh
x minimax --cfg apikey="<your api key>"
```

启动 codex 并接入 MiniMax 模型

```sh
x codex minimax
```

## 使用

```sh
x codex minimax|mm
```