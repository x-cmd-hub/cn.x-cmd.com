---
url: /mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

管理长期迭代任务（创建、执行、监控、停止）


::: tip job 工作流详解：
1. run 创建任务，AI 自动生成执行计划并迭代执行
2. 每次迭代 AI 执行一个子任务，更新进度
3. 当所有子任务完成或达到 max-iterations 时停止，生成 DONE.md
4. 可随时用 status 查看进度，用 stop 强制终止



init、iter、exec 均为内部实现，用户统一通过 run 创建任务。
:::

::: tip job-id 使用技巧：
- 自定义 ID：`x agent run --job-id fix-bug-123 "Fix login"`
- 跨命令追踪：`run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- 默认 ID：时间戳格式，如 260527_193035
:::

::: tip 输出格式选择：
- 默认（tty）: 交互式表格，可点选操作
- --tsv: 制表符分隔，适合命令行过滤 `x agent job ls --active | grep error`
- --yml: YAML 结构化，适合 AI 解析和脚本处理
- --csv: 逗号分隔，兼容 Excel 等工具
:::


## 例子

示例: 创建并执行任务，自动迭代直到完成

```sh
x agent run "Refactor authentication module"
```

示例: 指定 job-id + 迭代上限，方便追踪

```sh
x agent run --job-id auth-fix --max-iterations 50 "Fix OAuth"
```

示例: YAML 格式列出活跃任务（AI 可解析）

```sh
x agent job ls --yml --active
```

示例: 查看指定任务的完整状态（YAML，包含文件列表和运行状态）

```sh
x agent job status --job-id auth-fix --yml
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | 列出所有任务，支持多种格式和过滤 |
| [x agent job status](#x-agent-job-status) | 查看单个任务的详细状态（进度、迭代、文件、运行状态）。

tty 下带颜色高亮，--yml 下输出纯结构化数据。 |
| [x agent job run](#x-agent-job-run) | 使用预定义 agent 配置运行任务，自动构建提示词并执行。 |
| [x agent job stop](#x-agent-job-stop) | 停止指定任务的后台进程（任务状态会被保留） |
| [x agent job retry](#x-agent-job-retry) | 重新执行一个已存在的任务，保留描述和配置，清除旧执行状态 |
| [x agent job rm](#x-agent-job-rm) | 删除指定的任务目录（运行中的任务需先 stop） |


### x agent job ls

列出所有任务，支持多种格式和过滤


- **例子**:

示例: 终端下进入交互选择，非终端输出 TSV

```sh
x agent job ls
```

示例: YAML 格式列出活跃任务（AI 可读）

```sh
x agent job ls --active --yml
```

示例: CSV 导出已完成任务

```sh
x agent job ls --completed --csv > done.csv
```

示例: YAML 格式列出失败任务

```sh
x agent job ls --failed --yml
```

示例: 查看自定义目录下的任务

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **使用**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--job-dir` |  | 指定任务父目录（默认 ~/.x-cmd/data/agent/job/） |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--active` | 只显示活跃任务（有 PLAN.md 但无 DONE.md） |
| `--completed` | 只显示已完成任务（有 DONE.md） |
| `--failed` | 只显示失败任务（存在 ERROR.md 或退出码非 0） |
| `--csv` | CSV 格式（适合导入 Excel） |
| `--tsv` | TSV 格式（默认非终端输出，适合管道处理） |
| `--yml` | YAML 格式（结构化，适合 AI 解析和脚本处理） |
| `--app` | 交互式应用模式（终端下默认，可点选查看/删除） |


### x agent job status

查看单个任务的详细状态（进度、迭代、文件、运行状态）。

tty 下带颜色高亮，--yml 下输出纯结构化数据。



::: tip status 输出字段说明：
- job/jobdir: 任务 ID 和完整目录路径
- status: 任务状态（active/completed/failed/interrupted/unknown）
- running: 后台进程是否存活（通过 worker isalive 检测）
- progress: 完成百分比和 TODO 进度
- iteration: 当前迭代 / 最大迭代
- ai: AI 状态、工作类型、退出信号、建议
- stats: 修改文件数、测试状态、响应数
- time: 创建和更新时间
- core_files: 核心文件列表（AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md 等）
- response_files: 历次迭代的响应文件列表

--yml 稳定字段: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description status 取值: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **例子**:

示例: 查看最近任务的状态（彩色）

```sh
x agent job status
```

示例: 指定 job-id，YAML 格式输出（AI 可解析）

```sh
x agent job status --job-id mytask --yml
```

示例: 通过目录路径查看

```sh
x agent job status --job-dir ~/.x-cmd/data/agent/job/260527_193035
```

示例: 获取状态并通过 AI 总结

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

示例: LLM 优化格式输出（含阅读指南和 DONE.md 内容）

```sh
x agent job status --llms
```

- **使用**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 任务目录路径（位置参数，与 --job-dir 二选一） |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--job-dir` |  | 指定任务目录路径 |
| `--job-id` |  | 指定任务 ID（最便捷，无需知道完整路径） |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yml` | 强制纯 YAML 输出（无颜色，结构化，适合 AI 解析） |
| `--llms` | LLM 优化输出（前置阅读指南 + YAML 数据 + 自动嵌入 DONE.md 内容） |


### x agent job run

使用预定义 agent 配置运行任务，自动构建提示词并执行。



::: tip 快捷别名：`x agent run` 等同于 `x agent job run`
完整参数和用例请参见 `x agent run --help`
:::


- **使用**:

```sh
x agent job run
```

### x agent job stop

停止指定任务的后台进程（任务状态会被保留）


- **例子**:

示例: 停止指定任务

```sh
x agent job stop --job-id job-260527_193035
```

示例: 停止第一个运行中的任务

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **使用**:

```sh
x agent job stop [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--job-id` |  | 要停止的任务 ID |


### x agent job retry

重新执行一个已存在的任务，保留描述和配置，清除旧执行状态


- **例子**:

示例: 重新执行已有任务 my-task

```sh
x agent job retry --job-id my-task
```

示例: 保留原 PLAN.md 重新执行

```sh
x agent job retry --job-id my-task --keep-plan
```

- **使用**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--job-id` |  | 要重新执行的任务 ID（必须已存在） |
| `--job-dir` |  | 指定任务父目录 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--keep-plan` | 保留现有 PLAN.md，不重新生成 |
| `--max-iterations` | 重新执行时的最大迭代次数 |
| `--harness` | 指定 AI harness |


### x agent job rm

删除指定的任务目录（运行中的任务需先 stop）


- **例子**:

示例: 删除任务 my-task

```sh
x agent job rm --job-id my-task
```

- **使用**:

```sh
x agent job rm [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--job-id` |  | 要删除的任务 ID |
| `--job-dir` |  | 指定任务父目录 |
