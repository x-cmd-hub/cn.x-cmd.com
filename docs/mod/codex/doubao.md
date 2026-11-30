---
url: /mod/codex/doubao.md
---
# x codex doubao

启动 codex 并接入豆包模型


::: tip
默认会使用 `x doubao` 模块配置模型和 Coding Plan API Key，你可以通过运行 `x doubao init` 命令切换模型或重新配置 API Key
:::

::: tip
也可以使用 `export DOUBAO_API_KEY="<your api key>"` 来配置豆包 Coding Plan 的 API key，以便 codex 能正常访问豆包模型
:::


## 例子

交互配置 doubao 的 Coding Plan API key，该配置会被用于 codex 模块，同时也会被应用于 doubao、claude 等 LLM 应用模块

```sh
x doubao init
```

一句命令直接配置 doubao 的 Coding Plan API key，该配置会被用于 codex 模块，同时也会被应用于 doubao、claude 等 LLM 应用模块

```sh
x doubao --cfg codingapikey="<your api key>"
```

启动 codex 并接入豆包模型

```sh
x codex doubao
```

## 使用

```sh
x codex doubao
```