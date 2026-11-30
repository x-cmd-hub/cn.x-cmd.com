---
url: /mod/gemini/model.md
---
# x gemini model

获取模型的信息

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gemini model ls](#x-gemini-model-ls) | 列出所有模型 |
| [x gemini model ll](#x-gemini-model-ll) | 获取模型的信息 |
| [x gemini model set](#x-gemini-model-set) | 设置模型 |
| [x gemini model get](#x-gemini-model-get) | 获取当前使用的模型 |


### x gemini model ls

列出所有模型


- **使用**:

```sh
x gemini model ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 输出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x gemini model ll

获取模型的信息


- **使用**:

```sh
x gemini model ll
```

### x gemini model set

设置模型


- **使用**:

```sh
x gemini model set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型 |


### x gemini model get

获取当前使用的模型


- **使用**:

```sh
x gemini model get
```