---
url: /mod/claude/cookbook-2.md
---

# Claude Code 接入智谱 GLM-5 模型教程 - x claude zhipu 配置指南

## 🤔 为什么选择 `x claude zhipu`？

1.  **⚡ 简化配置**：告别繁琐配置，不再需要翻看 Claude Code 文档研究如何修改环境变量或 Base URL。
2.  **🤝 双剑合璧**：既保留了 Claude Code 优秀的任务编排和终端执行能力，又享受到了智谱 AI 在代码生成、bug 修复上的专业水准。
3.  **⚡ 快速配置**：整个适配过程不到 5 秒。

## 🚀 快速上手

你不需要配置复杂的代理，也不需要手动编辑 `config` 文件，只需要以下几步：

### 1️⃣ 配置智谱 AI API Key

在获取[智谱 AI API Key](https://open.bigmodel.cn/usercenter/proj-mgmt/apikeys) 之后，无需手动修改复杂的配置文件，直接使用 `x-cmd` 的交互式命令即可完成环境初始化。

```bash
# 配置 zhipu API key
x zhipu init
```

- **交互式配置**：系统会提示你输入刚才获取的 API Key 以及设置使用的 AI 模型（如 glm-5）。

- **自动保存**：x-cmd 会自动将密钥安全地配置到全局环境变量中，供后续的 `x claude` 和 zhipu 相关模块调用。

### 2️⃣ 一行命令开启新世界

在终端直接输入：

```bash
x claude zhipu
```

一旦设置完成，它会自动为你完成所有的适配工作（包括依赖安装与环境配置），并直接唤起你熟悉的 Claude Code 界面。

### 3️⃣ 开始 Coding！

现在，你可以像平常一样对它下令：
*   "帮我重构这个 Python 函数，提高代码可读性。"
*   "分析这段 JavaScript 代码的时间复杂度。"
*   "根据这个需求文档，生成对应的数据库表结构。"

你会发现，它不仅理解能力强，而且在处理复杂逻辑时思路清晰，代码质量高。

## ❓ 常见问题 (FAQ)

### ❌ Q1：使用 x claude zhipu 会影响 Claude Code 原有的功能吗？

不会。`x claude zhipu` 的本质是更换了底层的推理引擎（Model Backend）。Claude Code 强大的 Agent 能力（如读取文件、执行测试命令、搜索代码）依然保留，只是它现在听从的是智谱 AI 的指令调度。

### 🔑 Q2：我需要每次使用都输入 API Key 吗？

不需要。`x-cmd` 会安全地管理你的配置。第一次配置完成后，后续只需输入 `x claude zhipu` 即可直接进入工作状态。

### 💪 Q3：智谱 AI 的模型在处理代码时真的够强吗？

`x claude zhipu` 接入的是智谱 AI **最新发布的 GLM-5 模型**，该版本在代码理解、生成和调试方面进行了全面优化。

