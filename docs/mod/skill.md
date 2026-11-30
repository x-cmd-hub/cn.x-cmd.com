---
url: /mod/skill.md
---
# x skill

管理 Agent Skills，增强 LLM 任务执行能力。



Skills 是可复用的能力扩展，用于增强 LLM 在特定任务上的表现。

本模块支持浏览、添加、移除和管理多种 AI agent 的 skills。


::: tip 快速开始：
1. 运行 'x skill lr' 查看所有可用 skills
2. 运行 'x skill ls' 查看当前项目已激活的 skills
3. 运行 'x skill suggest' 获取 AI 推荐的 skills
:::

::: tip Skill 来源前缀：
- clawhub/*        — Clawhub 平台
- x-mod/*          — x-cmd 内置模块
- &lt;author&gt;/&lt;name&gt;  — awesome 列表，自动缓存（如 anthropics/pptx）
- GitHub URL       — 从仓库直接安装
:::

::: tip x-mod/* 代表 x-cmd 内置模块。使用 'x &lt;mod&gt; --help' 获取文档。
跨会话保留在 AGENTS.md 中备注即可。
:::

::: tip Agent skill 目录（指定 --agent 时）：
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     其他   → .agents/skills/

不指定 --agent 时，默认同时安装到 .agents/skills/ 和 .claude/skills/。

全局作用域：~/.&lt;agent&gt;/skills/    使用 --skill-dir 可覆盖。
:::


## 例子

示例: 列出所有可用 skills

```sh
x skill lr
```

示例: 列出当前项目已激活的 skills

```sh
x skill ls
```

示例: 自动应用 AI 推荐的 skills

```sh
x skill suggest --auto
```

示例: 添加 pptx skill

```sh
x skill add anthropics/pptx
```

示例: 仅为 claude-code agent 添加 pptx skill

```sh
x skill add anthropics/pptx --agent claude
```

示例: 从 GitHub 仓库添加多个 skills

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

示例: 从当前项目移除 skill-creator skill

```sh
x skill rm --skill-dir .claude/skills anthropics/skill-creator
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x skill ls-remote](/mod/skill/ls-remote.md) | 列出所有可用 skills（从远程仓库） |
| [x skill ls](/mod/skill/ls.md) | 列出当前项目已激活的 skills |
| [x skill info](/mod/skill/info.md) | 显示指定 skill 的索引信息 |
| [x skill cat](/mod/skill/cat.md) | 显示指定 skill 的完整内容 |
| [x skill which](/mod/skill/which.md) | 显示指定 skill 的文件路径 |
| [x skill update](/mod/skill/update.md) | 更新 skill 数据索引 |
| [x skill suggest](/mod/skill/suggest.md) | 根据项目上下文推荐合适的 skills |
| [x skill dir](/mod/skill/dir.md) | 总结、列出指定的 Skill 目录 |
| [x skill add](/mod/skill/add.md) | 添加 skill 到当前项目（默认安装到 .agents/skills/ 和 .claude/skills/） |
| [x skill rm](/mod/skill/rm.md) | 从当前项目移除 skill |
