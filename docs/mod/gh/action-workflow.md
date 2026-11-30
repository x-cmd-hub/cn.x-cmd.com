---
url: /mod/gh/action-workflow.md
---
# x gh action workflow

工作流管理

## 例子

罗列存储库中的工作流

```sh
x gh action workflow ls --repo <owner/repo>
```

罗列显示目标工作流的运行信息

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

通过 workflow_dispatch 事件运行工作流

```sh
x gh action workflow dispatch --repo <owner/repo> <workflow_id>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh action workflow ls](#x-gh-action-workflow-ls) | 交互式表格显示工作流信息 |
| [x gh action workflow ll](#x-gh-action-workflow-ll) | 罗列存储库中的工作流 |
| [x gh action workflow view](#x-gh-action-workflow-view) | 罗列显示目标工作流的运行信息 |
| [x gh action workflow run](#x-gh-action-workflow-run) | 通过 workflow_dispatch 事件运行工作流 |
| [x gh action workflow disable](#x-gh-action-workflow-disable) | 禁用工作流 |
| [x gh action workflow enable](#x-gh-action-workflow-enable) | 启用工作流 |


### x gh action workflow ls

交互式表格显示工作流信息


- **使用**:

```sh
x gh action workflow ls
```

### x gh action workflow ll

罗列存储库中的工作流


- **使用**:

```sh
x gh action workflow ll
```

### x gh action workflow view

罗列显示目标工作流的运行信息


- **使用**:

```sh
x gh action workflow view|v <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流的 ID (可通过 `x gh action workflow ls` 获取) |


### x gh action workflow run

通过 workflow_dispatch 事件运行工作流


- **例子**:

通过 workflow_dispatch 事件运行 &lt;workflow 名为 Lint&gt; 工作流

```sh
x gh action workflow run --repo <owner/repo> Lint
```

通过 workflow_dispatch 事件运行 &lt;远程文件 .github/workflows/lint.yml&gt; 工作流并传递定义的键值对 JSON 参数

```sh
x gh action workflow run --repo <owner/repo> -f name=x-cmd -f msg=hello lint.yml
x gh action workflow run --repo <owner/repo> --inputs '{"name":"x-cmd","msg":"hello"}' lint.yml

```

通过 workflow_dispatch 事件运行工作流并传递标准输入流的键值对 JSON 参数

```sh
echo '{"name":"x-cmd"}' | x gh action workflow run --repo <owner/repo> --inputs - .id=<workflow_id>
```

- **使用**:

```sh
x gh action workflow run|dispatch <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流名称 或 工作流文件相对路径 或 .id=&lt;工作流 ID&gt; |


### x gh action workflow disable

禁用工作流


- **使用**:

```sh
x gh action workflow disable <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流的 ID (可通过 `x gh action workflow ls` 获取) |


### x gh action workflow enable

启用工作流


- **使用**:

```sh
x gh action workflow enable <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流的 ID (可通过 `x gh action workflow ls` 获取) |
