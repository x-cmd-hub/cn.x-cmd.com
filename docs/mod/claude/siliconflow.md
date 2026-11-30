---
url: /mod/claude/siliconflow.md
---
# x claude siliconflow

启动 claude-code 并接入硅基流动 API 模型


::: tip
使用 `x siliconflow --cfg apikey="<your api key>"` 来配置 API key，以便 claude-code 能正常访问硅基流动 API 模型
:::


## 例子

交互配置 siliconflow 的 API key，该配置会被用于 claude 模块，同时也会被应用于 siliconflow、codex 等 LLM 应用模块

```sh
x siliconflow init
```

一句命令直接配置 siliconflow 的 API key，该配置会被用于 claude 模块，同时也会被应用于 siliconflow、codex 等 LLM 应用模块

```sh
x siliconflow --cfg apikey="<your api key>"
```

启动 claude-code 并接入硅基流动 API 模型

```sh
x claude sili
```

## 使用

```sh
x claude siliconflow|sili
```