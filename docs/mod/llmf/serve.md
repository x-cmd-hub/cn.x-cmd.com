---
url: /mod/llmf/serve.md
---
# x llmf serve

启动 API 服务器模式，提供 OpenAI 兼容的 HTTP 接口

## 例子

示例: 启动 API 服务

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

## 使用

```sh
x llmf serve [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | 指定模型文件路径（GGUF 格式） |
| `--mmproj` &lt;FPATH&gt; |  | 指定多模态投影模型路径（LLaVA 视觉模型，GGUF 格式） |
| `-p`, `--port` &lt;PORT&gt; |  | 设置服务监听端口 |
| `--host` &lt;IPADDR&gt; |  | 设置服务监听地址 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--nobrowser` | 启动时不自动打开浏览器 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x llmf serve --](#x-llmf-serve) | 传递原生 llamafile 服务器参数 |
| [x llmf serve getembedding](#x-llmf-serve-getembedding) | 生成文本的向量表示（Embedding），需使用 bge 系列模型 |


### x llmf serve --

传递原生 llamafile 服务器参数


- **使用**:

```sh
x llmf serve -- <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | llamafile --server 的额外参数 |


### x llmf serve getembedding

生成文本的向量表示（Embedding），需使用 bge 系列模型


- **使用**:

```sh
x llmf serve getembedding [OPTIONS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要生成向量的文本字符串 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;FPATH&gt; |  | 从文件读取文本内容 |
