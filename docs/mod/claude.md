---
url: /mod/claude.md
---
# x claude

claude-code 是由 Anthropic 团队开发的终端 AI 编程代理，集成 Claude Opus 或 Sonnet 模型，可读取本地代码库、生成补丁、执行命令、运行测试，并自动创建 Git 提交与 PR。

它具备对大型代码库的语义搜索能力，支持子代理任务拆分，并通过自然语言指令协助完成日常开发工作，提升效率。

项目地址：https://github.com/anthropics/claude-code


::: tip x-cmd 提供了多种方式来使用第三方模型运行 claude-code：
- 即调即用：使用 `x claude mm`（MiniMax）、`x claude glm`（智谱）、`x claude or`（OpenRouter）等命令，从对应模块获取 API Key 直接运行 claude-code
- 全局配置：使用 `x claude use glm` 将配置写入 ~/.claude/settings.json，之后直接运行 `claude` 命令就会使用该模型
- 项目配置：使用 `x claude use --project glm` 将配置写入当前项目的 .claude/settings.local.json，仅影响当前项目
:::


## 例子

使用 Claude Code

```sh
x claude
```

启动 FZF App，以交互方式浏览和管理本地会话

```sh
x claude sess
```

移除 Claude Code 在每次提交时自动添加的 Co-Author 签名

```sh
x claude attribution rm
```

设定 Claude Code 状态栏使用 el 主题（默认主题）

```sh
x claude stl setup
```

统计最近 7 天的 token 使用情况和成本

```sh
x claude usage
```

启动 claude-code 并接入 DeepSeek V4 模型

```sh
x claude ds
```

配置 claude-code 使用 MiniMax Coding Plan

```sh
x claude use minimax
```

配置 claude-code 使用 Xiaomi Token Plan 套餐

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

## 使用

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yolo` | 自动批准所有操作（--dangerously-skip-permissions 的别名） |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claude use](/mod/claude/use.md) | 配置 claude-code 使用指定的第三方模型提供商 |
| [x claude unuse](/mod/claude/unuse.md) | 移除 claude-code 的第三方模型提供商配置，恢复使用默认 Anthropic API |
| [x claude openrouter](/mod/claude/openrouter.md) | 启动 claude-code 并通过 OpenRouter 接入 AI 模型 |
| [x claude deepseek](/mod/claude/deepseek.md) | 启动 claude-code 并接入 DeepSeek 模型 |
| [x claude kimi](/mod/claude/kimi.md) | 启动 claude-code 并接入 kimi code 模型 |
| [x claude moonshot](/mod/claude/moonshot.md) | 启动 claude-code 并接入 Moonshot AI 模型 |
| [x claude zhipu](/mod/claude/zhipu.md) | 启动 claude-code 并接入智谱模型 |
| [x claude siliconflow](/mod/claude/siliconflow.md) | 启动 claude-code 并接入硅基流动 API 模型 |
| [x claude doubao](/mod/claude/doubao.md) | 启动 claude-code 并接入豆包模型 |
| [x claude ali](/mod/claude/ali.md) | 启动 claude-code 并接入阿里云百炼模型 |
| [x claude baidu](/mod/claude/baidu.md) | 启动 claude-code 并接入百度千帆模型 |
| [x claude tencent](/mod/claude/tencent.md) | 启动 claude-code 并接入腾讯云模型 |
| [x claude mthreads](/mod/claude/mthreads.md) | 启动 claude-code 并接入摩尔线程模型 |
| [x claude minimax](/mod/claude/minimax.md) | 启动 claude-code 并接入 MiniMax 模型 |
| [x claude skill](/mod/claude/skill.md) | 管理 Claude Skills |
| [x claude statusline](/mod/claude/statusline.md) | 管理 Claude Code 的状态栏组件（等同于 x theme statusline） |
| [x claude usage](/mod/claude/usage.md) | 分析 token 的使用情况和成本 |
| [x claude session](/mod/claude/session.md) | 管理 Claude Code 的本地会话数据 |
| [x claude create](/mod/claude/create.md) | 初始化创建 Claude Code 的插件、技能、钩子等 |
| [x claude setting](/mod/claude/setting.md) | 管理 Claude Code 的本地设置配置文件 |
| [x claude attribution](/mod/claude/attribution.md) | 管理 AI 生成内容的署名配置 |
