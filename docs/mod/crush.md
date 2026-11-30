---
url: /mod/crush.md
---
# x crush

crush 是由 Charm 团队使用 Go 开发的 AI 辅助工具，具备强大的代码分析能力，支持与语言服务器协议（LSP）集成，提供流畅的交互式问答体验。

它可在终端中运行，为开发者提供上下文感知的智能建议和代码解释，尤其适用于本地开发流程中的快速诊断和辅助决策。

项目地址：https://github.com/charmbracelet/crush


::: tip
使用 x gemini 和 x openai 设置的 API Key 会通过环境变量 OPENAI_API_KEY 和 GEMINI_API_KEY 传递给 crush 使用。
:::


## 例子

启动交互模式运行

```sh
x crush
```

启动并输出调试日志

```sh
x crush -d
```

在指定目录下以调试模式运行

```sh
x crush -d -c /path/to/project
```

运行单条非交互式指令

```sh
x crush run "Explain the use of context in Go"
```

以危险模式运行（自动接受所有权限）

```sh
x crush -y
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x crush init](#x-crush-init) | 使用交互模式初始化 crush 模块配置 |
| [x crush cfg](#x-crush-cfg) | 管理与 crush 模块相关的配置文件和偏好设置 |
| [x crush cur](#x-crush-cur) | 管理 crush 模块的当前会话默认值 |


### x crush init

使用交互模式初始化 crush 模块配置


- **使用**:

```sh
x crush init|--init
```

### x crush cfg

管理与 crush 模块相关的配置文件和偏好设置



::: info
- proxy: 为 API 请求设置网络代理
:::


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | 清除当前会话的所有默认值，并恢复为配置文件中的默认值 |
| [x crush cfg cat](#x-crush-cfg-cat) | 显示当前会话中所有默认值 |
| [x crush cfg set](#x-crush-cfg-set) | 设置 crush 模块使用的会话默认值 |


### x crush cfg clear

清除当前会话的所有默认值，并恢复为配置文件中的默认值


- **使用**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

显示当前会话中所有默认值


- **使用**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

设置 crush 模块使用的会话默认值


- **使用**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `proxy=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | 代理配置 |


### x crush cfg set proxy=

代理配置


- **使用**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

管理 crush 模块的当前会话默认值



::: info
- proxy: 为 API 请求设置网络代理
:::


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | 设置 crush 模块使用的会话默认值 |


### x crush cur set

设置 crush 模块使用的会话默认值


- **使用**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `proxy=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | 代理配置 |


### x crush cur set proxy=

代理配置


- **使用**:

```sh
x crush cur|--cur set proxy=
```