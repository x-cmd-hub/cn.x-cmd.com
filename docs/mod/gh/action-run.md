---
url: /mod/gh/action-run.md
---
# x gh action run

工作流运行管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh action run ls](#x-gh-action-run-ls) | 交互式表格显示工作流运行信息 |
| [x gh action run ll](#x-gh-action-run-ll) | 罗列存储库的工作流运行信息 |
| [x gh action run info](#x-gh-action-run-info) | 获取工作流运行信息 |
| [x gh action run view](#x-gh-action-run-view) | 罗列显示目标工作流运行的作业信息 |
| [x gh action run cancel](#x-gh-action-run-cancel) | 取消工作流运行信息 |
| [x gh action run rerun](#x-gh-action-run-rerun) | 重新运行工作流 |
| [x gh action run browse](#x-gh-action-run-browse) | 使用浏览器打开工作流运行的作业 |
| [x gh action run log](#x-gh-action-run-log) | 查看工作流运行日志 |


### x gh action run ls

交互式表格显示工作流运行信息


- **例子**:

交互式表格显示 x-cmd/xx 仓库的工作流

```sh
x gh action run ls -r x-cmd/xx
```

- **使用**:

```sh
x gh action run ls
```

### x gh action run ll

罗列存储库的工作流运行信息


- **例子**:

终端表格显示 x-cmd/xx 仓库的工作流

```sh
x gh action run ll -r x-cmd/xx
```

- **使用**:

```sh
x gh action run ll
```

### x gh action run info

获取工作流运行信息


- **例子**:

显示 x-cmd/xx 仓库中运行 ID 9458657731 的详细信息

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **使用**:

```sh
x gh action run info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流运行 ID（可通过 `x gh action run ls` 获取） |


### x gh action run view

罗列显示目标工作流运行的作业信息


- **例子**:

显示 x-cmd/xx 仓库, ID为 9458657731 工作流运行的作业信息

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **使用**:

```sh
x gh action run view|v <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流运行ID (可通过 `x gh action run ls` 获取) |


### x gh action run cancel

取消工作流运行信息


- **例子**:

取消 x-cmd/xx 仓库, ID为 9458657731 工作流运行的作业信息

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **使用**:

```sh
x gh action run cancel <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流运行ID (可通过 `x gh action run ls` 获取) |


### x gh action run rerun

重新运行工作流


- **例子**:

重新运行 x-cmd/xx 仓库, ID为 9458657731 工作流运行的作业信息

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **使用**:

```sh
x gh action run rerun <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流运行ID (可通过 `x gh action run ls` 获取) |


### x gh action run browse

使用浏览器打开工作流运行的作业


- **例子**:

用浏览器打开 x-cmd/xx 仓库, ID为 9458657731 工作流运行的作业信息

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **使用**:

```sh
x gh action run browse|b <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流运行ID (可通过 `x gh action run ls` 获取) |


### x gh action run log

查看工作流运行日志


- **例子**:

查看 x-cmd/xx 仓库, ID为 9458657731 工作流运行的运行日志

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **使用**:

```sh
x gh action run log <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 工作流运行ID (可通过 `x gh action run ls` 获取) |
