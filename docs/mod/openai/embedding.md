---
url: /mod/openai/embedding.md
---
# x openai embedding

文本向量计算

## 例子

使用 text-embedding-ada-002 模型创建嵌入向量

```sh
x openai embedding create --input "x-cmd" --model "text-embedding-ada-002"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x openai embedding create](#x-openai-embedding-create) | 创建表示输入文本的嵌入向量 |


### x openai embedding create

创建表示输入文本的嵌入向量


- **使用**:

```sh
x openai embedding create
```