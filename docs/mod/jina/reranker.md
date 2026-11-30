---
url: /mod/jina/reranker.md
---
# x jina reranker

信息检索

## 例子

列出所有的信息检索模型

```sh
x jina reranker model ls
```

使用 "\n" 分隔符切割 LICENSE 文件中并查找 how are you 向量相似度最高的前三条句子

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

在文件 a 和文件 b 中查找哪个文件的内容与 how are you 的相似度最高

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | 信息检索模型管理 |
| [x jina reranker generate](#x-jina-reranker-generate) | 信息检索 |


### x jina reranker model

信息检索模型管理


- **例子**:

以交互的方式列出可用的向量模型

```sh
x jina reranker model ls
```

设置向量模型为 jina-reranker-v1-base-en

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | 列出可用的排序模型 |
| [x jina reranker model set](#x-jina-reranker-model-set) | 设置信息检索模型 |
| [x jina reranker model get](#x-jina-reranker-model-get) | 获取当前使用的信息检索模型 |


### x jina reranker model ls

列出可用的排序模型


- **使用**:

```sh
x jina reranker model ls
```

### x jina reranker model set

设置信息检索模型


- **使用**:

```sh
x jina reranker model set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 模型名字 |


### x jina reranker model get

获取当前使用的信息检索模型


- **使用**:

```sh
x jina reranker model get
```

### x jina reranker generate

信息检索


- **例子**:

使用 "\n" 分隔符切割 LICENSE 文件中并查找 how are you 向量相似度最高的前三条句子

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

在文件 a 和文件 b 中查找哪个文件的内容与 how are you 的相似度最高

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **使用**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-t`, `--top` | 展示条数 |
| `--yml` | 以 yml 格式输出结果 |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | 需查询信息 |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | 分隔符 |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | 需要检索的文件 |


### x jina reranker generate -q

需查询信息


- **使用**:

```sh
x jina reranker generate -q|--query
```

### x jina reranker generate -s

分隔符


- **使用**:

```sh
x jina reranker generate -s|--sep
```

### x jina reranker generate -f

需要检索的文件


- **使用**:

```sh
x jina reranker generate -f|--file <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件路径 |
