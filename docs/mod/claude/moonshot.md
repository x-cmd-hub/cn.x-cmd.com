---
url: /mod/claude/moonshot.md
---
# x claude moonshot

启动 claude-code 并接入 Moonshot AI 模型


::: tip
使用 `x moonshot --cfg apikey="<your api key>"` 来配置 API key，以便 claude-code 能正常访问 Moonshot AI 模型
:::


## 例子

交互配置 Moonshot 的 API key，该配置会被用于 claude 模块，同时也会被应用于 moonshot、codex 等 LLM 应用模块

```sh
x moonshot init
```

一句命令直接配置 Moonshot 的 API key，该配置会被用于 claude 模块，同时也会被应用于 moonshot、codex 等 LLM 应用模块

```sh
x moonshot --cfg apikey="<your api key>"
```

启动 claude-code 并接入 Moonshot AI 模型

```sh
x claude moonshot
```

## 使用

```sh
x claude moonshot
```