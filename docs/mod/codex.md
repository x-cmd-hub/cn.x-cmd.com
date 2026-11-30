---
url: /mod/codex.md
---
# x codex

codex 是由 OpenAI 开发的终端 AI 编程代理工具，支持读取本地代码库、运行 shell 命令、生成代码补丁，并以对话方式协助开发任务。

它可连接 OpenAI API，结合语义理解和上下文感知能力，帮助开发者在终端中快速完成代码生成、重构、调试与测试等操作。

codex 支持安全模式、自动批准策略、以及多轮自然语言交互，适用于现代开发流程中的 AI 助手角色。

项目地址：https://github.com/openai/codex

## 例子

启动交互式对话模式

```sh
x codex
```

使用自然语言提示生成代码

```sh
x codex e "用 Rust 实现冒泡排序"
```

直接执行自然语言描述的命令

```sh
x codex e "显示当前目录文件大小，并按大小排序"
```

使用指定的 API Key 登录 Codex

```sh
x codex login --api-key "OPENAI_API_KEY"
```

指定模型版本运行 Codex

```sh
x codex --model gpt-4.1
```

在只读沙箱中运行生成的命令

```sh
x codex --sandbox read-only
```

开启自动化模式（失败时才请求人工确认）

```sh
x codex --full-auto
```

启用网页搜索功能并查询最新 Rust async 库

```sh
x codex --search "最新的 Rust async 库"
```

将 skill 机制注入到用户级 Codex 环境中

```sh
x codex skill
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x codex deepseek](/mod/codex/deepseek.md) | 启动 codex 并接入 DeepSeek 模型 |
| [x codex kimi](/mod/codex/kimi.md) | 启动 codex 并接入 kimi k2 模型 |
| [x codex zhipu](/mod/codex/zhipu.md) | 启动 codex 并接入智谱模型 |
| [x codex minimax](/mod/codex/minimax.md) | 启动 codex 并接入 MiniMax 模型 |
| [x codex doubao](/mod/codex/doubao.md) | 启动 codex 并接入豆包模型 |
| [x codex skill](/mod/codex/skill.md) | 管理用户级 Codex 中的 skill 机制 |
