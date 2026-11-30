---
url: /mod/hub/rag.md
---
# x hub rag

RAG 知识库 — 搜索、上传、管理个人知识库文档

## 例子

在知识库中搜索问题答案（默认搜索 mod + 个人知识库）。

```sh
x hub rag ask <question>
```

仅搜索 x-cmd 官方模块文档。

```sh
x hub rag ask <question> --scope mod
```

上传文件并加入 AI 检索索引（消耗 token）。

```sh
x hub rag upload <file>
```

列出已上传的知识库文件。

```sh
x hub rag list
```

查看当月 RAG token 用量。

```sh
x hub rag quota
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hub rag ask](#x-hub-rag-ask) | 在知识库中搜索问题答案。默认搜索 mod 和个人知识库，可通过 --scope 指定范围。 |
| [x hub rag upload](#x-hub-rag-upload) | 上传文件并加入 AI 检索索引，按文件大小消耗 token（约 1 字节 = 1 token）。上传后需等 AutoRAG 下个同步周期（最长 1 小时）才能被搜到。token 配额不足时整个上传被拒绝。 |
| [x hub rag list](#x-hub-rag-list) | 列出已上传的个人知识库文件（平铺展示所有文件）。 |
| [x hub rag delete](#x-hub-rag-delete) | 删除知识库中的指定文件或目录（目录整体递归删除）。已消耗的索引 token 不退还。 |
| [x hub rag quota](#x-hub-rag-quota) | 查看当月 RAG token 用量、剩余额度与重置时间。 |


### x hub rag ask

在知识库中搜索问题答案。默认搜索 mod 和个人知识库，可通过 --scope 指定范围。


- **使用**:

```sh
x hub rag ask <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要搜索的问题。 |


### x hub rag upload

上传文件并加入 AI 检索索引，按文件大小消耗 token（约 1 字节 = 1 token）。上传后需等 AutoRAG 下个同步周期（最长 1 小时）才能被搜到。token 配额不足时整个上传被拒绝。


- **使用**:

```sh
x hub rag upload|put <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要上传的文件路径。 |


### x hub rag list

列出已上传的个人知识库文件（平铺展示所有文件）。


- **使用**:

```sh
x hub rag list|ls
```

### x hub rag delete

删除知识库中的指定文件或目录（目录整体递归删除）。已消耗的索引 token 不退还。


- **使用**:

```sh
x hub rag delete|rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要删除的文件名或目录路径。 |


### x hub rag quota

查看当月 RAG token 用量、剩余额度与重置时间。


- **使用**:

```sh
x hub rag quota
```