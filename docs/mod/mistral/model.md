---
url: /mod/mistral/model.md
---
# x mistral model

模型查看与管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mistral model ls](#x-mistral-model-ls) | 列出所有模型 |
| [x mistral model get](#x-mistral-model-get) | 获取当前使用的模型 |
| [x mistral model set](#x-mistral-model-set) | 设置当前使用的模型 |


### x mistral model ls

列出所有模型


- **使用**:

```sh
x mistral model ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 输出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x mistral model get

获取当前使用的模型


- **使用**:

```sh
x mistral model get
```

### x mistral model set

设置当前使用的模型


- **使用**:

```sh
x mistral model set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |
