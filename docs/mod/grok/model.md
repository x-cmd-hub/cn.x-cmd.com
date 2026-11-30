---
url: /mod/grok/model.md
---
# x grok model

模型查看与管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x grok model ls](#x-grok-model-ls) | 列出所有模型 |
| [x grok model set](#x-grok-model-set) | 设置模型 |
| [x grok model get](#x-grok-model-get) | 获取当前使用的模型 |


### x grok model ls

列出所有模型


- **使用**:

```sh
x grok model ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 输出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x grok model set

设置模型


- **使用**:

```sh
x grok model set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型 |


### x grok model get

获取当前使用的模型


- **使用**:

```sh
x grok model get
```