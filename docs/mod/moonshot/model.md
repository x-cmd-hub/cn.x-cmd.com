---
url: /mod/moonshot/model.md
---
# x moonshot model

模型查看与管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x moonshot model ls](#x-moonshot-model-ls) | 列出所有模型 |
| [x moonshot model set](#x-moonshot-model-set) | 设置模型 |
| [x moonshot model get](#x-moonshot-model-get) | 获取当前使用的模型 |


### x moonshot model ls

列出所有模型


- **使用**:

```sh
x moonshot model ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 输出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x moonshot model set

设置模型


- **使用**:

```sh
x moonshot model set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型<br>`kimi-latest` &#124; `moonshot-v1-8k` &#124; `moonshot-v1-32k` &#124; `moonshot-v1-128k` |


### x moonshot model get

获取当前使用的模型


- **使用**:

```sh
x moonshot model get
```