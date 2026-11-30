---
url: /mod/claude/cookbook-11.md
---

# Claude Code 切换 Gemini 3.0 模型教程 - x claude router 配置指南

::: warning 重要提醒
**claude-code-router 已无法正常使用**。Claude Code 在 2.x 版本中变更了内部认证逻辑，而 claude-code-router 未做适配。项目代码最后一次更新停留在 2026-01-06，疑似已停止维护。

详情见 [claude-code-router GitHub Issue](https://github.com/musistudio/claude-code-router/issues)。
:::

**`x claude router`** 集成了 [claude-code-router](https://github.com/musistudio/claude-code-router)，让 Claude Code 不再局限于 Anthropic 的模型，而是可以接入 Gemini 3.0。

## 第一步：获取 Gemini API Key

想要体验 Gemini 3.0，首先需要一把钥匙：

1.  访问 [Google AI Studio 平台](https://aistudio.google.com/app/api-keys)，使用 Google 账号登录。
2.  点击 **"Get API key"** 创建密钥。
    *   *Google 对 Gemini 系列提供免费层级（Free Tier），足以覆盖个人开发者绝大部分的 Coding 需求。*
    *   *目前 Gemini API 中没有 gemini-3-pro-preview 的免费层级，你需要将 Google 账号升级为付费账号才能继续体验 Gemini 3.0。*

## 第二步：配置路由策略

拿到 API Key 之后，按以下步骤即可完成配置。

```bash
# 1. 配置 Gemini API key
x gemini init
# 也可以通过 x-cmd 配置 Gemini 的 API Key -> x gemini --cfg apikey="<your_api>"

# 2. 配置 claude code 使用 Gemini 3.0 模型
x claude router setup --gemini gemini-3-pro-preview
```

## 第三步：启动 Claude Code!

一切准备就绪，现在是见证“蓝星最强”实力的时刻了。

```bash
# 启动！让 Gemini 3.0 正式接管你的 Claude Code
x claude router code
```

