---
url: /mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

初始化 agent 配置，交互式选择并设置默认 AI 工具


::: tip x agent init 是做什么的？
它帮你选择并配置默认的 AI 工具（例如 Claude Code、Codex、Kimi CLI）。

通常只需要运行一次；之后可以用 `x agent --cfg` 查看或修改默认工具。

注意：init 不等于 setup。
- init：选择默认 AI 工具，检查登录 / API key 状态。
- setup：把 x-cmd 的提示词和技能安装到 AI 工具目录里。

建议先运行 `x agent init`，再运行 `x agent setup`。

想临时切换工具而不改默认配置？用 `x agent --cur set zero_harness=<工具名>`。
:::

::: tip 支持的 AI 工具：
- claude / claude-* — Claude Code 及其各平台变体
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + DeepSeek model
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — 开源多模型工具
- kimi-cli — Kimi 命令行工具
:::


## 例子

示例: 初始化配置，交互式选择默认 AI 工具（最小化模式）

```sh
x agent init
```

示例: 完整配置模式，显示所有支持的 AI 工具

```sh
x agent init --full
```

## 使用

```sh
x agent init
```