---
url: /mod/openai/finetuning.md
---
# x openai finetuning

微调模型管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x openai finetuning ls](#x-openai-finetuning-ls) | 列出组织微调作业 |
| [x openai finetuning create](#x-openai-finetuning-create) | 创建一个微调作业 |
| [x openai finetuning retrieve](#x-openai-finetuning-retrieve) | 获取有关微调作业的信息 |
| [x openai finetuning cancel](#x-openai-finetuning-cancel) | 立即取消微调作业 |
| [x openai finetuning event](#x-openai-finetuning-event) | 列出微调事件 |


### x openai finetuning ls

列出组织微调作业


- **使用**:

```sh
x openai finetuning ls
```

### x openai finetuning create

创建一个微调作业


- **使用**:

```sh
x openai finetuning create
```

### x openai finetuning retrieve

获取有关微调作业的信息


- **使用**:

```sh
x openai finetuning retrieve <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 微调作业的ID |


### x openai finetuning cancel

立即取消微调作业


- **使用**:

```sh
x openai finetuning cancel <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 微调作业的ID |


### x openai finetuning event

列出微调事件


- **使用**:

```sh
x openai finetuning event <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 微调作业的ID |
