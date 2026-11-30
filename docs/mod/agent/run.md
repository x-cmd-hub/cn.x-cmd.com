---
url: /mod/agent/run.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> run

[快捷别名] 等同于 `x agent job run`，使用预定义 agent 配置运行任务


::: tip
快捷别名：`x agent run` 是 `x agent job run` 的快捷形式，两者完全等价
:::

::: tip run vs exec 的区别：
- run: 需要 agent.md 配置文件，适合标准化、可复用的工作流
- exec: 直接描述需求，适合一次性、探索性的任务

run 支持 exec 的所有参数（--harness, --max-iterations 等）
:::

::: tip agent.md 文件格式示例：
```
# Role
You are a senior frontend developer.

# Rules
- Use TypeScript
- Follow React best practices
```

支持文件: GOAL.md, AGENTS.md, AGENT.md, agent.md, SKILL.md, skill.md, CLAUDE.md, CODEX.md, GEMINI.md
:::

::: tip 常用参数组合：
--yolo: 自动确认危险操作（如删除文件）

--skill: 加载额外技能，如 `x agent run --skill python --skill docker ./agent.md "deploy"`

--goal: 覆盖配置文件中的任务目标

--prompt: 追加系统提示词
:::


## 例子

示例: 使用 agent.md 配置执行标准化任务

```sh
x agent run ./agent.md "Implement OAuth2 login"
```

示例: yolo 模式自动部署（无需确认危险操作）

```sh
x agent run --yolo ./deployment-agent/ "Deploy to production"
```

示例: 指定 job-id + 加载技能，方便后续追踪状态

```sh
x agent run --job-id auth-refactor --skill python ./backend-agent/ "Refactor auth"
```

示例: 限制迭代次数 + 调试模式，快速定位问题

```sh
x agent run --max-iterations 10 --debug ./test-agent/ "Fix failing tests"
```

示例: 指定 harness + 连续会话，长任务保持上下文

```sh
x agent run --harness claude --continuous ./chat-agent/ "Implement chat feature"
```

## 使用

```sh
x agent run [OPTIONS] [FLAGS] <#1> <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | agent 配置文件或目录路径 |
| `#n` | 附加参数/描述文本 |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--skill` |  | 加载额外技能（可多次使用） |
| `--job-dir` |  | 任务记录目录父路径 |
| `--job-id` |  | 任务 ID（默认自动生成时间戳，如 260527_193035） |
| `--goal` |  | 覆盖任务目标描述 |
| `--prompt` |  | 追加系统提示词 |
| `--exp` |  | 注入历史经验教训（影响 AI 决策） |
| `--harness` |  | 指定 AI 工具接口 |
| `--max-iterations` |  | 最大迭代次数（防止无限循环，默认 100） |
| `--inrow` |  | 连续无进展即停止的阈值（默认 2） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--continuous` | 连续会话模式（所有迭代共享同一 session，保留完整上下文） |
| `--debug` | 输出调试日志，查看每次迭代的内部请求 |
