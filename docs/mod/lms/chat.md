---
url: /mod/lms/chat.md
---
# x lms chat

与 LM Studio 聊天

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x lms chat request](#x-lms-chat-request) | 发起请求 |


### x lms chat request

发起请求


- **使用**:

```sh
x lms chat request [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 参数内容将会以空格相连，作为 question 发布给 AI |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--temperature`, `-t` |  | 控制模型生成结果的多样性，取值大于等于 0，当 temperature 较高时，模型会更加随机 |
| `--seed` |  | 控制作业的可重复性。传入相同的种子和作业参数应该产生相同的结果，但在极少数情况下可能会有所不同。如果没有指定种子，将生成一个。 |
| `--maxtoken` |  | 控制模型响应的最大令牌长度 |
| `--jina` |  | 通过 jina reader 将网页内容，作为上下文传递给 AI |
| `--ddgo` |  | 将 ddgo 搜索内容作为上下文传递给 AI |
| `--tldr` |  | 将 tldr 内容作为上下文传递给 AI |
| `--eval` |  | 将执行命令的结果作为上下文传递给 AI |
| `-e` |  | 将变量的值作为上下文传递给 AI |
| `--file`, `-f` |  | 将文件内容作为上下文传递给 AI |
| `--kv` |  | 指定 key-value 键值对，作为上下文传递给 AI |
| `--session` |  | 指定 session 的值 |
| `--minion` |  | 指定 minion 文件 |
| `--history`, `-n` |  | 指定作为上下文的历史条数 |
| `--model` |  | 指定 AI 模型 |
| `-p`, `--pipe` |  | 指定获取 pipe 进来的内容 |
| `--tool`, `--allowed-tools` |  | 允许使用以逗号或空格分隔的工具名称列表（例如“writefile,writefile,shcmd”) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-P`, `--nopipe` | 指定不获取 pipe 进来的内容 |
| `-c` | 请求 AI 前确认一遍要发送的内容 |
| `--edit` | 在终端编辑请求的内容 |
| `--question` | 请求的内容 |
| `--reasoning` | 显示 AI 的推理过程 |
| `--no-reasoning` | 不显示 AI 的推理过程，默认开启 |
| `--stream` | 使用流式输出，默认开启 |
| `--no-stream` | 不使用流式输出 |
| `--require-question` | 不允许空的请求内容 |
| `--start-with-repl` | 在发送请求前启动 REPL 模式 |
| `--end-with-repl` | 在发送请求后启动 REPL 模式（交互模式下：默认行为） |
| `--start-without-repl` | 在发送请求前不启动 REPL 模式 |
| `--end-without-repl` | 在发送请求后不启动 REPL 模式 |
| `--without-repl` | 不启动 REPL 模式 |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x lms chat request request](#x-lms-chat-request-request) |  |


### x lms chat request request




- **使用**:

```sh
x lms chat request request
```