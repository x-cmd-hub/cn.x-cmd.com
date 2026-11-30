---
url: /mod/claude/zhipu.md
---
# x claude zhipu

启动 claude-code 并接入智谱模型


::: tip
使用 `x zhipu --cfg apikey="<your api key>"` 来配置 API key，以便 claude-code 能正常访问智谱模型
:::


## 例子

交互配置智谱的 API key，该配置会被用于 claude 模块，同时也会被应用于 zhipu、codex 等 LLM 应用模块

```sh
x zhipu init
```

一句命令直接配置智谱的 API key，该配置会被用于 claude 模块，同时也会被应用于 zhipu、codex 等 LLM 应用模块

```sh
x zhipu --cfg apikey="<your api key>"
```

启动 claude-code 并接入智谱模型

```sh
x claude zhipu
```

## 使用

```sh
x claude zhipu
```