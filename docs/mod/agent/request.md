---
url: /mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

单次非交互式执行 AI 简单任务，发送提示词后自动运行命令/修改文件并退出


::: tip request vs job 的选择：
- request: 一次性问答，如"解释代码"、"生成正则"


- job: 复杂长期任务，需要多轮迭代自动执行，如"重构整个模块"
:::

::: tip 安全与权限警告：
`x agent request` 设计为无人值守执行，内部会开启 AI 工具的自动执行权限：


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi 等：对应 yolo / auto-approve 模式



这意味着 AI 会自动运行命令、读写文件、修改代码，**不会弹出确认提示**。



建议只在隔离环境、容器、CI 或已做好备份的本地项目中使用。
:::


## 例子

示例: 单次问答——解释代码

```sh
x agent request "Explain this code"
```

示例: 指定 AI 工具 + 附加代码文件进行评审

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

示例: 附加多个文件，生成 API 文档

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

示例: 生成内容并保存到文件（强制覆盖）

```sh
x agent request --output result.md --overwrite "Write a README"
```

示例: 要求 JSON 格式输出，便于脚本解析

```sh
x agent request --json "List all exported functions in this module"
```

示例: 绑定工作目录，AI 可以读写项目文件

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

示例: 简单转换任务，跳过思考节省 token

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

示例: 只读模式分析代码，禁止修改文件和执行命令

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

示例: 允许读写文件，但禁止执行命令

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

示例: 管道输入 + AI 分析

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## 使用

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 提示词内容，支持自然语言描述任务 |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--harness` |  | 指定 AI 工具（覆盖默认配置） |
| `-f`, `--file` |  | 附加文件到提示词，文件内容会注入到提示词中（可多次使用） |
| `-o`, `--output` |  | 将 AI 响应保存到指定文件，配合 --overwrite 可强制覆盖 |
| `--tool` |  | 粗粒度限制 AI 的可操作范围，默认 all 表示不限制。

仅 x-chat、claude harness 支持，其他 harness 会忽略并提示警告。

可选值：
- all: 不限制（默认），保持各 harness 原有的自动执行权限
- read-only: 只允许读取/搜索（读文件、grep/glob、网络搜索），禁止修改文件和执行命令
- read-write: read-only + 允许读写文件，禁止执行命令 |
| `--stdout-file` |  | 捕获 AI 执行过程中的标准输出到文件 |
| `--stderr-file` |  | 捕获 AI 执行过程中的错误输出到文件 |
| `--timeout` |  | 请求超时时间（秒），0 表示不超时 |
| `--workspace` |  | 绑定工作目录，启用状态记忆，AI 可以在工作目录中创建/读取状态文件 |
| `--session-desc` |  | 自定义当前 session 的描述 |
| `--reference-workspace` |  | 引用外部工作空间作为只读上下文，不修改外部目录 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--overwrite` | 强制覆盖已存在的输出文件（需配合 --output） |
| `--debug` | 输出原始 JSON 和事件日志，用于排查问题 |
| `--json` | 要求 AI 以 JSON 格式输出，方便脚本解析 |
| `--pipe` | 从管道/标准输入读取内容附加到提示词 |
| `--new-workspace-session` | 绑定 workspace 但每次 request 都新建 session |
| `--no-thinking` | 跳过 AI 思考过程，直接输出结果（节省 token） |
