---
url: /mod/claude/mthreads.md
---
# x claude mthreads

启动 claude-code 并接入摩尔线程模型


::: tip
使用 `x mthreads --cfg apikey="<your api key>"` 来配置 API key，以便 claude-code 能正常访问摩尔线程模型
:::


## 例子

交互配置摩尔线程的 API key，该配置会被用于 claude 模块，同时也会被应用于 codex 等 LLM 应用模块

```sh
x mthreads init
```

一句命令直接配置摩尔线程的 API key，该配置会被用于 claude 模块，同时也会被应用于 codex 等 LLM 应用模块

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

启动 claude-code 并接入摩尔线程模型

```sh
x claude mt
```

## 使用

```sh
x claude mthreads|mt
```