---
url: /mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

将 x-cmd 集成到 Claude、Codex、Cursor、Kimi 等 AI 工具中，提供统一的 AI 任务管理接口。



支持两种工作模式：
1. request - 单次快速调用，适合简单问答
2. job - 长期任务迭代执行，自动规划、执行、直到完成


::: tip
首次使用建议先运行 `x agent setup` 完成初始化，再运行 `x agent --cfg zero_harness=claude` 设置默认 AI 工具
:::

::: tip 快速开始：
1. `x agent request "解释这段代码"` —— 单次问答
2. `x agent run "添加单元测试"` —— 自动迭代完成任务
3. `x agent run ./agent.md "修复 bug"` —— 使用预定义配置运行
:::

::: tip Harness 是 AI 工具的调用接口。常用选项：
- claude —— Claude Code（功能最全面，推荐）
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + DeepSeek model
- kimi-cli —— Kimi 命令行工具
- gemini-cli —— Google Gemini
- opencode —— 开源多模型工具

完整列表见 `x agent --cfg` 提示
:::

::: tip job 任务数据默认保存在 `~/.x-cmd/data/agent/job/` 下，每个任务一个目录（以时间戳命名）
使用 `--job-id` 可以跨命令引用同一任务，例如：



`x agent run --job-id mytask ./agent.md "do it"` 然后 `x agent job status --job-id mytask`
:::

::: tip `tdown` 是 `teardown` 的简写，表示拆卸 / 拆除配置。
它做的事情与 setup 相反：撤销 setup 写入的 x-cmd 提示词与 skill0 软链。
:::

::: tip claude-code 需要 2.1.41+ 才支持 `claude auth` 子命令
升级命令：`x env use claude-code` 或 `npm install -g @anthropic-ai/claude-code`
:::


## 例子

示例: 初始化并选择默认 AI 工具

```sh
x agent init
```

示例: 首次配置 AI 工具

```sh
x agent setup
```

示例: 设置 Claude 为默认工具

```sh
x agent --cfg zero_harness=claude
```

示例: 单次 AI 问答

```sh
x agent request "Explain this code"
```

示例: 创建并执行长期任务

```sh
x agent run "Add unit tests"
```

示例: 使用配置运行标准化任务

```sh
x agent run ./agent.md "Fix the bug"
```

示例: 在 workspace 中启动交互式 AI 对话

```sh
x agent chat --workspace ./myproject
```

示例: 查看任务状态（YAML 格式）

```sh
x agent job status --job-id mytask --yml
```

示例: 解析 Claude Code 会话日志，提取每轮成本与效率数据

```sh
x agent stat parse claude --session-id <uuid>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x agent init](/mod/agent/init.md) | 初始化 agent 配置，交互式选择并设置默认 AI 工具 |
| [x agent setup](/mod/agent/setup.md) | 一键配置所有主流 AI 工具，自动安装 x-cmd 提示词和技能 |
| [x agent tdown](/mod/agent/tdown.md) | 拆卸 (teardown) setup 配置，移除 x-cmd 提示词和 skill0 软链 |
| [x agent unify](/mod/agent/unify.md) | 合并分散的 AI 工具配置到统一的 ~/AGENTS.md |
| [x agent request](/mod/agent/request.md) | 单次非交互式执行 AI 简单任务，发送提示词后自动运行命令/修改文件并退出 |
| [x agent chat](/mod/agent/chat.md) | 启动交互式 AI 对话，支持会话复用和 workspace 绑定 |
| [x agent --cfg](/mod/agent/--cfg.md) | 持久化配置（写入文件，跨 shell 会话生效） |
| [x agent --cur](/mod/agent/--cur.md) | 临时配置（仅当前 shell 会话生效，不写入文件） |
| [x agent run](/mod/agent/run.md) | [快捷别名] 等同于 `x agent job run`，使用预定义 agent 配置运行任务 |
| [x agent isready](/mod/agent/isready.md) | 检查 agent 是否已完成初始化配置 |
| [x agent job](/mod/agent/job.md) | 管理长期迭代任务（创建、执行、监控、停止） |
| [x agent stat](/mod/agent/stat.md) | [实验性] 从 AI agent 会话日志提取按 turn 粒度的成本与效率统计数据 |
| [x agent classify](/mod/agent/classify.md) | 使用 LLM 将内容自动分类到预定义的类别（--category 定义候选类别，参数 `-` 读取 stdin） |
