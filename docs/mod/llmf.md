---
url: /mod/llmf.md
---
# x llmf

基于 llamafile 运行本地大语言模型，无需依赖、无需配置。



主要功能：
- 启动本地 API 服务器 (serve)，支持 OpenAI 兼容接口
- 命令行对话模式 (cli)，快速生成文本
- 交互式聊天 (chat)，支持多轮对话
- 模型管理 (model)，支持下载/导入/导出/查询
- 文本分词 (tokenize)，分析文本 token 数量



支持模型格式：GGUF、llamafile


::: tip 使用提示：
1. 首次使用运行 'x llmf init' 进行交互式配置
2. 使用 'x llmf serve --nobrowser' 启动 API 服务
3. 在终端用 '@l' 快捷指令进行聊天
4. 模型存储在 ~/.x-cmd/data/llmf/model/ 目录
:::


## 例子

示例: 交互式初始化配置

```sh
x llmf init
```

示例: 启动 API 服务

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

示例: 命令行快速生成文本

```sh
x llmf cli -p 'Write a Python function'
```

示例: 列出本地模型

```sh
x llmf model ls
```

示例: 下载指定模型

```sh
x llmf model download llava/v1.5-7b/q4_k.gguf
```
# 介绍



llmf (LLM file) 是一个用来下载常用大语言模型的管理工具，目标是:


- 下载和管理大语言模型
- 采用 llamafile 运行 LLM（ llama.cpp 提供后台服务 以及 客户端两种运行模式 ）
- 为其它的本地语言模型运行器提供模型，例如 [catai](/pkg/catai.md)



TODO:


- 根据用户本地的显卡硬件情况，下载最佳的 llama.cpp 版本

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x llmf serve](/mod/llmf/serve.md) | 启动 API 服务器模式，提供 OpenAI 兼容的 HTTP 接口 |
| [x llmf cli](/mod/llmf/cli.md) | 命令行交互模式，快速执行单次文本生成任务 |
| [x llmf chat](/mod/llmf/chat.md) | 聊天模式，通过 OpenAI 兼容 API 进行多轮对话 |
| [x llmf model](/mod/llmf/model.md) | 本地模型管理，支持下载、导入、导出、查询 |
| [x llmf tokenize](/mod/llmf/tokenize.md) | 文本分词，分析文本转换为 token 的数量和详情 |
| [x llmf init](/mod/llmf/init.md) | 交互式初始化配置，引导设置默认模型和参数 |
| [x llmf --cfg](/mod/llmf/--cfg.md) | 配置管理，查看和修改持久化配置 |
| [x llmf --cur](/mod/llmf/--cur.md) | 当前会话默认值管理（临时覆盖，不持久化） |
