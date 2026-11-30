---
url: /mod/jina/embedding.md
---
# x jina embedding

用向量来表示文本的含义

## 例子

生成 "how are you" 字符串的向量数据

```sh
x jina embed generate how are you
```

生成 license 文件的字符串的向量数据

```sh
x jina embed generate --file license
```

通过流式生成 "how are you" 字符串的向量数据

```sh
echo how are you | x jina embed generate -
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | 向量模型管理 |
| [x jina embedding generate](#x-jina-embedding-generate) | 生成向量数据 |


### x jina embedding model

向量模型管理


- **例子**:

以交互的方式列出可用的向量模型

```sh
x jina embed model ls
```

设置向量模型为 jina-embeddings-v2-base-en

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | 列出可用的向量模型 |
| [x jina embedding model set](#x-jina-embedding-model-set) | 设置向量模型 |
| [x jina embedding model get](#x-jina-embedding-model-get) | 获取当前使用的向量模型 |


### x jina embedding model ls

列出可用的向量模型


- **使用**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

设置向量模型


- **使用**:

```sh
x jina embedding|embed model set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名字 |


### x jina embedding model get

获取当前使用的向量模型


- **使用**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

生成向量数据


- **例子**:

生成 "how are you" 字符串的向量数据

```sh
x jina embed generate how are you
```

生成 license 文件的字符串的向量数据

```sh
x jina embed generate --file license
```

- **使用**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-d`, `--data` |  | 生成向量数据的文本 |
| `-f`, `--file` |  | 将文件内容作为生成向量数据的文本 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yml` | 以 yml 格式输出结果 |
