---
url: /mod/codex/cookbook-4.md
---

# `x codex skill` - 聚合社区智慧，让你的 AI 助手瞬间掌握万物解析与自动化能力

**Skill（技能）** 是 AI 助手能力的延伸。如果说大模型是“大脑”，那么 Skill 就是它的“工具箱”。通过 x codex skill 命令，你可以快速从 x-cmd 社区 获取现成的技能（如文档解析、代码分析、API 调用等），并将其无缝集成到你的工作流中。

## 发现技能：探索社区的智慧

在开始之前，你可以浏览 x-cmd 社区预设的技能库。这些技能针对各种生产力场景进行了深度优化。

```bash
# 查询社区共享的 Agent Skills 列表
x codex skill ll
```

![1](/image/mod/codex.4_1.webp)

- 识别标识符：列表会展示如 anthropics/docx (Word 解析) 或 anthropics/frontend-design (前端设计) 等标识符。

- 查看详情：你可以通过该命令快速定位适合当前任务的 Skill。

## 安装技能：即插即用

当你发现某个技能符合项目需求时，使用 add 命令即可实现“一键增强”。

```bash
# 为当前项目添加 docx 深度解析技能
x codex skill add anthropics/docx
```

- 自动化操作：该命令会自动创建 `.codex/skills` 目录，并将 anthropics/docx 技能的相关文件下载进去。
- 零配置加载：无需修改任何全局配置。当你运行 x codex 时，AI 会自动扫描该目录并“觉醒”相关能力


## 管理技能：保持项目轻量

随着项目的演进，你可能需要清理或更新你的工具箱。

### 查看已安装技能

确认当前项目环境下 AI 拥有哪些“特异功能”：

```bash
x codex skill ls
```

### 移除不再需要的技能

保持项目整洁，避免 AI 在处理简单任务时因技能过多而产生干扰：

```bash
x codex skill rm anthropics/docx
```

## 常见问题 (FAQ)

### Q: 我可以自定义技能吗？

当然可以！你只需在 `.codex/skills` 下新建文件夹，编写执行脚本和 SKILL.md 即可。

### Q: 我可以从 GitHub URL 直接添加技能吗？

`x codex skill add` 正在不断迭代，未来将支持直接通过 GitHub URL 或私有 Git 仓库地址添加技能。
