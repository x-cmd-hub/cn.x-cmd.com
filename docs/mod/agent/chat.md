---
url: /mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

启动交互式 AI 对话，支持会话复用和 workspace 绑定


::: tip chat 是交互式对话模式，启动后会进入 AI 工具的原生交互界面
适合需要多轮沟通、逐步澄清、实时探索的场景
:::

::: tip
--workspace 绑定工作目录，AI 会在该目录下启动并读取 AGENTS.md

--reference-workspace 引用外部工作空间作为只读上下文
:::


## 例子

示例: 启动交互式 AI 对话

```sh
x agent chat
```

示例: 在 workspace 中启动交互式对话

```sh
x agent chat --workspace ./myproject
```

示例: 禁用思考模式，节省 token

```sh
x agent chat --no-thinking
```

## 使用

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 可选的初始提示词内容，进入交互界面前发送 |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--harness` |  | 指定 AI 工具（覆盖默认配置） |
| `-f`, `--file` |  | 附加文件到初始提示词（可多次使用） |
| `--workspace` |  | 绑定工作目录，AI 在该目录下启动并读取上下文 |
| `--reference-workspace` |  | 引用外部工作空间作为只读上下文 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--pipe` | 从管道/标准输入读取内容附加到初始提示词 |
| `--no-thinking` | 跳过 AI 思考过程，直接输出结果（节省 token） |
