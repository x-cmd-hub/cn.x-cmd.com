---
url: /mod/openai/model.md
---
# x openai model

获取模型的信息

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x openai model ls](#x-openai-model-ls) | 列出所有模型 |
| [x openai model ll](#x-openai-model-ll) | 获取模型的信息 |
| [x openai model set](#x-openai-model-set) | 设置模型 |
| [x openai model get](#x-openai-model-get) | 获取当前使用的模型 |


### x openai model ls

列出所有模型


- **使用**:

```sh
x openai model ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 输出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x openai model ll

获取模型的信息


- **使用**:

```sh
x openai model ll
```

### x openai model set

设置模型


- **使用**:

```sh
x openai model set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型 |


### x openai model get

获取当前使用的模型


- **使用**:

```sh
x openai model get
```