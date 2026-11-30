---
url: /mod/agent/stat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> stat

[实验性] 从 AI agent 会话日志提取按 turn 粒度的成本与效率统计数据


::: tip ⚠️ 实验性功能
命令名、子命令结构、输出字段格式可能在后续版本变更，请勿用于生产脚本。

欢迎在 https://github.com/x-cmd/x-cmd 提 issue 反馈。
:::

::: tip stat 从 AI agent 会话日志中提取按 turn 粒度的结构化统计数据，用于成本核算和效率评估。
一轮 turn = 从用户发送一条消息开始，到 AI 完成全部响应（含 tool call 循环）为止的完整过程。

每个 turn 提取 12 个字段：input/output/thinking/cache token 数、API 调用次数、人类等待时长、human_ratio、human_message（人类输入文本，作为按任务类型聚合的语义锚点）等。
:::

::: tip 输出格式按受众选择：
text   人类可读：摘要 + 模型占比 + 引用明细 + 异常 + 亮点（默认）

  brief  人类紧凑：一屏摘要 + 异常打标 + 趋势，适合终端/聊天窗口快速扫

  tsv    给 AI agent：表头 + 制表符分隔，逐 turn 全字段，喂 awk/Excel

  json   给 AI agent：JSON 数组，逐 turn 全字段，喂 jq/脚本
:::

::: tip 会话定位两种方式（二选一）：
&lt;file&gt;          直接传 JSONL 文件路径

  --session-id    传 session UUID，自动在 ~/.claude/projects/ 下查找

                  优先 cwd 对应的 project 目录，找不到再全局扫描
:::

::: tip
成本估算单位为人民币（CNY）。内置定价覆盖 Claude / DeepSeek / GLM / MiniMax 主流模型。
:::

::: tip cross 子命令用于跨会话统计——一次解析多个 session 的 JSONL，输出按 turn 粒度的数据流。
比 parse 多一列 session_id（溯源用），仅支持 tsv / json 格式，不支持人类可读报告（text / brief）。

AI Agent 消费 tsv 后，按 human_message 做任务语义分类、再 awk 聚合。

session 选择方式：--session-id id1,id2,...（指定多个）或 --all（全部，可配合 --since / --until / --project 过滤）。
:::

::: tip
pricing 子命令输出内置模型定价表（CNY/百万 token）。AI Agent 做跨会话费用计算时，先调 pricing 获取价格，再结合 cross 的 token 数据算钱。
:::


## 例子

示例: 解析指定 session UUID 的 Claude Code 会话（人类可读报告）

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

示例: 解析指定 JSONL 文件路径

```sh
x agent stat parse claude ~/.claude/projects/-Users-me-proj/session.jsonl
```

示例: 紧凑摘要，喂给 AI agent 当上下文

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

示例: 导出 TSV 给 Excel/awk 处理

```sh
x agent stat parse claude --session-id <uuid> --format tsv > stats.tsv
```

示例: 显示全部 turn（默认只显示被异常/亮点引用的）

```sh
x agent stat parse claude --session-id <uuid> --all
```

示例: 跨会话统计——获取近30天所有 turn 的 TSV 数据，AI Agent 按 human_message 分任务聚合

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

示例: 跨会话统计——指定多个 session UUID，JSON 输出

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

示例: 跨会话统计——按项目过滤，awk 按模型聚合 token

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --format tsv | tail -n +2 | awk -F'\t' '{input[$2]+=$3; output[$2]+=$4} END{for(m in input) printf "%s\t%d\t%d\n",m,input[m],output[m]}'
```

示例: 输出内置模型定价表（CNY/百万token），供 AI Agent 计算费用

```sh
x agent stat pricing --format tsv
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x agent stat parse](#x-agent-stat-parse) | 解析 AI agent 会话日志，按 turn 提取统计数据 |
| [x agent stat cross](#x-agent-stat-cross) | 跨会话统计——解析多个 Claude Code 会话，串成带 session_id 列的逐 turn 数据流，供 AI Agent 按 human_message 做任务级聚合分析 |
| [x agent stat pricing](#x-agent-stat-pricing) | 输出内置模型定价表（CNY/百万 token），供 AI Agent 计算跨会话费用时引用 |


### x agent stat parse

解析 AI agent 会话日志，按 turn 提取统计数据


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x agent stat parse claude](#x-agent-stat-parse-claude) | 解析 Claude Code 会话 JSONL 文件 |


### x agent stat parse claude

解析 Claude Code 会话 JSONL 文件


- **例子**:

示例: 按 UUID 解析（最常用，自动定位文件）

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

示例: 按文件路径解析

```sh
x agent stat parse claude ./session.jsonl
```

示例: 给 AI 看的紧凑摘要

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

示例: JSON 输出 + jq 取每轮模型

```sh
x agent stat parse claude --session-id <uuid> --format json | jq '.[].model'
```

示例: 增量解析（跳过前 1MB）

```sh
x agent stat parse claude --session-id <uuid> --offset 1048576
```

示例: 显示全部 turn（含 housekeeping）

```sh
x agent stat parse claude --session-id <uuid> --all
```

示例: 输出会分享/外发时，隐藏人类输入（含代码、密钥等）

```sh
x agent stat parse claude --session-id <uuid> --format tsv --no-human-message
```

- **使用**:

```sh
x agent stat parse claude [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Claude Code 会话 JSONL 文件路径（与 --session-id 二选一） |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--session-id` |  | Claude Code 会话 UUID，自动在 ~/.claude/projects/ 下查找（与 &lt;file&gt; 二选一） |
| `--offset` |  | 字节偏移，用于增量解析（跳过已处理部分） |
| `--format` |  | 输出格式 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--all` | 明细表显示全部 turn（含 housekeeping/未被引用的；默认仅显示被异常或亮点引用的） |
| `--no-human-message` | 不输出 human_message 字段（tsv 留空、json 为 null，列/字段结构不变）。分享或外发输出时使用——人类输入可能含代码、密钥、业务文本。 |


### x agent stat cross

跨会话统计——解析多个 Claude Code 会话，串成带 session_id 列的逐 turn 数据流，供 AI Agent 按 human_message 做任务级聚合分析


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x agent stat cross claude](#x-agent-stat-cross-claude) | 解析多个 Claude Code 会话 JSONL 文件，输出带 session_id 的逐 turn 统计数据。仅支持 tsv / json 格式（不含人类可读报告），供 AI Agent 消费。 |


### x agent stat cross claude

解析多个 Claude Code 会话 JSONL 文件，输出带 session_id 的逐 turn 统计数据。仅支持 tsv / json 格式（不含人类可读报告），供 AI Agent 消费。


- **例子**:

示例: 近30天全部 turn 的 TSV，AI Agent 按 human_message 分任务聚合

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

示例: 指定多个 session 输出 JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

示例: 按项目 + 时间过滤

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --since 1778700000 --format tsv
```

示例: 外发时隐藏人类输入

```sh
x agent stat cross claude --all --format tsv --no-human-message
```

- **使用**:

```sh
x agent stat cross claude [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--session-id` |  | 逗号分隔的会话 UUID 列表（与 --all 二选一） |
| `--since` |  | Unix 时间戳（秒），仅包含首条记录时间 &gt;= 此值的会话（需配合 --all） |
| `--until` |  | Unix 时间戳（秒），仅包含首条记录时间 &lt; 此值的会话（需配合 --all） |
| `--project` |  | 按项目目录名精确过滤（需配合 --all）。目录名即 ~/.claude/projects/ 下的子目录名（工作路径 / 替换为 -） |
| `--format` |  | 输出格式（仅 tsv / json，不支持 text / brief） |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--all` | 包含 ~/.claude/projects/ 下所有会话（与 --session-id 二选一） |
| `--no-human-message` | 不输出 human_message 字段（tsv 留空、json 为 null，列/字段结构不变）。分享或外发输出时使用——人类输入可能含代码、密钥、业务文本。 |


### x agent stat pricing

输出内置模型定价表（CNY/百万 token），供 AI Agent 计算跨会话费用时引用


- **例子**:

示例: 输出定价表 TSV，供 awk 或 AI Agent 引用

```sh
x agent stat pricing --format tsv
```

示例: 输出定价表 JSON

```sh
x agent stat pricing --format json
```

- **使用**:

```sh
x agent stat pricing [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--format` |  | 输出格式 |
