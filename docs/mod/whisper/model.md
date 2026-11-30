---
url: /mod/whisper/model.md
---
# x whisper model

管理本地模型

## 例子

查询模型存储位置

```sh
x whisper model which <model name>
```

将 base 模型导出到 model/test 目录

```sh
x whisper model export base model/test
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | 列出所有可下载模型 |
| [x whisper model which](#x-whisper-model-which) | 查询模型存储位置 |
| [x whisper model download](#x-whisper-model-download) | 下载指定模型 |
| [x whisper model export](#x-whisper-model-export) | 导出指定模型 |
| [x whisper model import](#x-whisper-model-import) | 导入指定模型 |
| [x whisper model rm](#x-whisper-model-rm) | 移除指定模型 |


### x whisper model ls

列出所有可下载模型


- **使用**:

```sh
x whisper model ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出 |
| `--csv` | 以 CSV 格式输出 |


### x whisper model which

查询模型存储位置


- **使用**:

```sh
x whisper model which <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |


### x whisper model download

下载指定模型


- **使用**:

```sh
x whisper model download <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |


### x whisper model export

导出指定模型


- **使用**:

```sh
x whisper model export <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |
| `#2` | 文件路径 |


### x whisper model import

导入指定模型


- **使用**:

```sh
x whisper model import <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件路径 |
| `#2` | 模型名称 |


### x whisper model rm

移除指定模型


- **使用**:

```sh
x whisper model rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名称 |
