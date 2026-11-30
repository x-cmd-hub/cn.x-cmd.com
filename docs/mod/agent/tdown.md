---
url: /mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

拆卸 (teardown) setup 配置，移除 x-cmd 提示词和 skill0 软链


::: info tdown 是 teardown 的简写，意思是拆卸 / 拆除配置，它会撤销 setup 所做的配置：
1. 从 ~/.agents/AGENTS.md、~/CLAUDE.md、~/.codex/AGENTS.md、~/.gemini/GEMINI.md、~/.config/opencode/AGENTS.md 中移除 x-cmd 提示词
2. 删除 ~/.agents、~/.claude、~/.codex、~/.config/opencode、~/.openclaw 下的 skills/skill0 软链
3. 如果 skills 目录为空，则一并删除

空 markdown 文件会保留；unify 产生的 ~/AGENTS.md 及符号链接不会受影响。
:::


## 例子

示例: 拆卸 x-cmd agent 配置（teardown）

```sh
x agent tdown
```

## 使用

```sh
x agent tdown
```