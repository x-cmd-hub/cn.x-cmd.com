---
url: /mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

skill0 是一类特殊的 skill ， 被设计为零号 skill. skill0 聚集在各领域的元知识，包含最佳实践 + 数据/行为约定（如 rule、score）. 我们减少信息密度，并敦促 LLM 通过工具来根据当前环境，从一手文档，网络，skill 社区实时获取（例如 x rfc , x cve, x wkp，agent-browser 等 工具)，建立在理解的前提下执行，并形成最适合的个性化 skill 集合以及记忆体。


::: tip
一般 skill 提供最新的操作指南、数据、知识、和方法论（内容丰富，但不一定会不断更新）。 skill0 聚集各领域的元知识（最佳实践 + 数据/行为约定，如 rule、score），装得少（设计如此），敦促 LLM 用合适工具（x wkp / x rfc / x cve、浏览器、搜索引擎 等）取最新知识，及当前环境最适合的实践。
:::

::: tip LLM 持续更新训练数据、方法论、思维链，但数据幻觉无解 — 难以指望 LLM 是无损压缩。社区、个人 skill 可能不更新，或有安全问题。
理念是：发挥 LLM 不断更新的能力，阅读外部的 skill ，在理解的前提下按当前环境用一手数据 + 形式逻辑求证，形成适合自身的 skill + 记忆体。
:::


## 例子

列出所有 sub-skill

```sh
x skill0 ls
```

TSV 输出，便于后续处理

```sh
x skill0 ls --tsv
```

解析 ccal 的 SKILL.md 路径

```sh
x skill0 which ccal
```

用 bucket/slug 形式

```sh
x skill0 which data/ccal
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x skill0 ls](/mod/skill0/ls.md) | 列出 skill0 catalog。TTY 表格，管道 TSV。 |
| [x skill0 which](/mod/skill0/which.md) | 把 sub-skill 名解析为绝对路径。 |
