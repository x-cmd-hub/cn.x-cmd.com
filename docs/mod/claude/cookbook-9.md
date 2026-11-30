---
url: /mod/claude/cookbook-9.md
---

# Claude Code 自动配置 MCP 服务器和 Skill 包 - x claude create 完整指南

## ✨ 核心功能：一站式环境搭建

`x claude cr` 会自动为你配置以下核心组件：

- 🔌 **MCP 服务器**：自动安装和配置最实用的 Model Context Protocol 服务器。
- 🎯 **技能包系统**：预装前端设计、技能创建等实用技能包，扩展 Claude 的专业能力。
- 🛠️ **开发工具链**：集成 Chrome DevTools、代码分析工具等，打造完整的开发生态。

## 🚀 快速开始

### 1️⃣ 基础环境：一键就绪

在项目根目录运行以下命令，快速搭建标准开发环境：

```bash
x claude cr
```

这会自动配置：
- 🐙 **GitHub MCP**：直接在对话中读取 GitHub 仓库代码、创建 PR、管理 Issue。
- 🧠 **Memory MCP**：赋予 Claude 长久记忆，记住你的项目规范和偏好。
- 💭 **Sequential-thinking MCP**：开启“深度思考”模式，让 AI 处理复杂逻辑时步骤更严谨。
- 📁 **Filesystem MCP**：提供更安全、符合规范的本地文件操作能力。
- 🎨 **技能包 (Skill Packs)**：预装前端设计与技能创建工具，让 AI 更懂业务。

### 2️⃣ 进阶模式：按需定制

如果你是全栈开发者，或者需要特定的工具链，我们还支持更灵活的配置：

*   **想要浏览器控制能力？** (抓取网页、UI 测试)
    ```bash
    x claude cr --chrome
    ```
*   **需要深度代码分析？** (使用 Serena 引擎进行重构建议)
    ```bash
    x claude cr --serena
    ```
*   **成年人全都要？** (安装所有可用工具，构建完整配置)
    ```bash
    x claude cr --all
    ```

## ❓ 常见问题 (FAQ)

### Q1：如果我已经配置过 Claude Code，运行这个会把我的配置覆盖吗？

**放心，不会。** `x claude cr` 采用增量配置策略。它会智能检测现有的 MCP 服务器和工具，**只安装缺失的部分**。你原有的自定义配置会得到保留。

### Q2：安装过程中报错了怎么办？

通常是因为缺少基础依赖（如 `npm` 或 `python`）。`x claude cr` 会尝试自动修复，但如果失败，请检查你的网络连接或权限。你也可以通过 `x claude doctor` (如果有此功能) 或查看日志来诊断问题。

### Q3：如何移除这些配置？

`x claude cr` 专注于“安装”。如果你想移除某个 MCP 服务器，可以 claude cod 的 MCP 管理命令：

```bash
x claude mcp remove <server-name>
```

或者手动编辑配置文件进行清理。

### Q4：Sequential-thinking (顺序思考) 是什么？有什么用？

这是一个强的 MCP 工具。它强制 Claude 在输出代码前，先在一个隐藏的块中进行结构化的逻辑推演。**对于复杂的重构任务或算法问题，开启这个功能可以显著降低 AI 的幻觉率，提高代码准确性。**
