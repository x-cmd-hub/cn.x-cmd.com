---
url: /mod/codex/deepseek.md
---
# x codex deepseek

启动 codex 并接入 DeepSeek 模型


::: tip
默认会使用 `x deepseek` 模块配置模型和 API Key，你可以通过运行 `x deepseek init` 命令切换模型或重新配置 API Key
:::

::: tip
从 Codex v0.80.0+ 版本起将废弃 chat/completions API，仅支持 responses API。如需继续使用不支持 responses API 的模型，可运行 `x env use codex=v0.80.0` 降级
:::


## 例子

交互配置 deepseek 的 API key，该配置会被用于 codex 模块，同时也会被应用于 deepseek、claude 等 LLM 应用模块

```sh
x deepseek init
```

一句命令直接配置 deepseek 的 API key，该配置会被用于 codex 模块，同时也会被应用于 deepseek、claude 等 LLM 应用模块

```sh
x deepseek --cfg apikey="<your api key>"
```

启动 codex 并接入 DeepSeek 模型

```sh
x codex ds
```

## 使用

```sh
x codex deepseek|ds
```