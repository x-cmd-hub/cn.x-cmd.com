---
url: /mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

定时任务管理（封装 x cron）


::: tip 'x claw cron' 是 'x cron' 在 claw 模块下的封装。
除 'add' 外，其他子命令均直接透传到底层 'x cron'。

'add' 会对命令参数做基础校验：如非 'x claw agentrequest' 开头会给出警告。

命名空间由系统内部管理，请勿尝试覆盖。
:::

::: tip
首次添加定时任务前，建议先确认用户时区，必要时使用 'x claw cron tz &lt;TZ&gt;' 子命令设置。
:::


## 例子

示例: 每天早上 9 点通过微信发送早报（消息包含 Goal/Tools/Steps/Output/Delivery）

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

示例: 设置时区为东八区（CST-8）

```sh
x claw cron tz CST-8
```

示例: 每天凌晨 2 点执行 Agent 生成的备份脚本

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

示例: 每天早上 8 点推送广州白云区天气预报

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

示例: 删除名为 morning-report 的任务

```sh
x claw cron rm --name "morning-report"
```

示例: 查看所有定时任务

```sh
x claw cron ls
```

示例: 测试表达式是否匹配当前时间

```sh
x claw cron match "0 9 * * *"
```

示例: 立即执行 morning-report 任务的命令

```sh
x claw cron exec --name "morning-report"
```

示例: 设置时区为上海

```sh
x claw cron tz Asia/Shanghai
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | 添加一个 cron 任务。第二个参数必须是可执行的命令字符串。 |
| [x claw cron rm](#x-claw-cron-rm) | 删除指定任务 |
| [x claw cron ls](#x-claw-cron-ls) | 列出所有任务 |
| [x claw cron match](#x-claw-cron-match) | 测试指定时间是否匹配 cron 表达式 |
| [x claw cron run](#x-claw-cron-run) | 前台运行 cron 守护进程 |
| [x claw cron exec](#x-claw-cron-exec) | 直接执行指定任务的命令（忽略时间匹配，用于测试） |
| [x claw cron tz](#x-claw-cron-tz) | 设置或查看时区 |
| [x claw cron history](#x-claw-cron-history) | 查看任务的执行详情（省略时间戳时显示最近一次） |


### x claw cron add

添加一个 cron 任务。第二个参数必须是可执行的命令字符串。



::: tip 第二个参数（命令）必须是可执行字符串，不能用需要 TTY 的交互式命令。
若任务需通知用户或调用 AI Agent：使用 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;''。&lt;msg&gt; 会发送给一个没有记忆的全新 Agent，因此必须在消息中明确包含：Goal、Tools、Steps、Output、Delivery。

若为纯机械任务（无需 Agent/消息）：使用任意可执行命令，例如 'bash /path/to/agent-generated-backup.sh'。
:::

::: tip
首次添加定时任务前，建议先确认用户时区，必要时使用 'x claw cron tz &lt;TZ&gt;' 子命令设置。
:::


- **例子**:

示例: 每天早上 9 点通过微信发送早报（消息包含 Goal/Tools/Steps/Output/Delivery）

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

示例: 每天凌晨 2 点执行 Agent 生成的备份脚本

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

示例: 每天早上 8 点推送广州白云区天气预报

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

- **使用**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | cron 时间表达式（如 '0 9 * * *'） |
| `#2` | 要执行的命令。通常应为 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"'，
用于启动 AI Agent 并向用户发消息。如不需要 Agent/消息，也需是可执行的具体命令，不可是交互式命令。
 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--name` | 任务名称（必须唯一） |
| `--desc` | 任务描述 |
| `--once` | 只执行一次，执行后自动删除 |


### x claw cron rm

删除指定任务


- **例子**:

示例: 删除名为 morning-report 的任务

```sh
x claw cron rm --name "morning-report"
```

- **使用**:

```sh
x claw cron rm [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--name` | 任务名称 |


### x claw cron ls

列出所有任务


- **例子**:

示例: 查看所有定时任务

```sh
x claw cron ls
```

- **使用**:

```sh
x claw cron ls
```

### x claw cron match

测试指定时间是否匹配 cron 表达式


- **例子**:

示例: 测试表达式是否匹配当前时间

```sh
x claw cron match "0 9 * * *"
```

- **使用**:

```sh
x claw cron match
```

### x claw cron run

前台运行 cron 守护进程


- **例子**:

示例: 前台启动定时任务守护进程

```sh
x claw cron run
```

- **使用**:

```sh
x claw cron run
```

### x claw cron exec

直接执行指定任务的命令（忽略时间匹配，用于测试）


- **例子**:

示例: 立即执行 morning-report 任务的命令

```sh
x claw cron exec --name "morning-report"
```

- **使用**:

```sh
x claw cron exec [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--name` | 任务名称 |


### x claw cron tz

设置或查看时区


- **例子**:

示例: 设置时区为上海

```sh
x claw cron tz Asia/Shanghai
```

- **使用**:

```sh
x claw cron tz
```

### x claw cron history

查看任务的执行详情（省略时间戳时显示最近一次）


- **例子**:

示例: 查看 morning-report 任务的最近一次执行详情

```sh
x claw cron history morning-report
```

示例: 查看 morning-report 任务指定时间戳的执行详情

```sh
x claw cron history morning-report 1752300000
```

- **使用**:

```sh
x claw cron history <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 任务名称 |
| `#2` | 执行时间戳（unix epoch），省略则显示最近一次 |
