---
url: /mod/agent/setup.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> setup

一键配置所有主流 AI 工具，自动安装 x-cmd 提示词和技能


::: info setup 会完成以下配置：
1. 创建 ~/AGENTS.md（如果不存在），注入 x-cmd 使用提示词
2. 安装 skills 到 ~/.agents、~/.claude、~/.codex、~/.gemini、~/.config/opencode
3. 配置各 AI 工具读取 ~/AGENTS.md

运行一次即可，后续更新用 `x agent unify`
:::


## 例子

示例: 首次配置，自动设置所有 AI 工具

```sh
x agent setup
```

## 使用

```sh
x agent setup
```