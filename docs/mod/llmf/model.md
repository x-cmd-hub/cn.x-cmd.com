---
url: /mod/llmf/model.md
---
# x llmf model

本地模型管理，支持下载、导入、导出、查询

## 例子

示例: 列出本地已下载模型

```sh
x llmf model ls
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | 管理默认模型设置 |
| [x llmf model ls](#x-llmf-model-ls) | 列出本地已下载的模型 |
| [x llmf model la](#x-llmf-model-la) | 交互式浏览所有可下载模型（TUI 界面） |
| [x llmf model info](#x-llmf-model-info) | 查看模型详细信息 |
| [x llmf model which](#x-llmf-model-which) | 查询模型的本地存储路径 |
| [x llmf model download](#x-llmf-model-download) | 从模型仓库下载指定模型 |
| [x llmf model export](#x-llmf-model-export) | 导出本地模型到指定目录 |
| [x llmf model import](#x-llmf-model-import) | 导入外部 GGUF 文件为本地模型 |
| [x llmf model remove](#x-llmf-model-remove) | 删除本地已下载的模型 |


### x llmf model default

管理默认模型设置


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | 查看当前默认模型 |
| [x llmf model default set](#x-llmf-model-default-set) | 设置默认模型 |


### x llmf model default get

查看当前默认模型


- **使用**:

```sh
x llmf model default get
```

### x llmf model default set

设置默认模型


- **使用**:

```sh
x llmf model default set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |


### x llmf model ls

列出本地已下载的模型


- **使用**:

```sh
x llmf model ls
```

### x llmf model la

交互式浏览所有可下载模型（TUI 界面）


- **使用**:

```sh
x llmf model la
```

### x llmf model info

查看模型详细信息


- **使用**:

```sh
x llmf model info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |


### x llmf model which

查询模型的本地存储路径


- **使用**:

```sh
x llmf model which <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |


### x llmf model download

从模型仓库下载指定模型


- **使用**:

```sh
x llmf model download <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |


### x llmf model export

导出本地模型到指定目录


- **例子**:

将本地 llava/llama-3-8b-v1_1/int4.gguf 模型导出到目标目录里面

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **使用**:

```sh
x llmf model export <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |
| `#2` | 目标目录路径 |


### x llmf model import

导入外部 GGUF 文件为本地模型


- **例子**:

将源文件导入为本地 llava/llama-3-8b-v1_1/int4.gguf 模型

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **使用**:

```sh
x llmf model import <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 源文件路径 |
| `#2` | 目标模型名称 |


### x llmf model remove

删除本地已下载的模型


- **使用**:

```sh
x llmf model remove <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |
