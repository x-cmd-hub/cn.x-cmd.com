---
url: /mod/claude/cookbook-5.md
---

# 激活 DeepSeek-V4-Pro Max 模式与 1M 上下文，榨干国产旗舰模型的性能

DeepSeek-V4-Pro 是当前国产最强的编程模型：

- **代码能力登顶**：Codeforces 3206 分（超越 GPT-5.4），LiveCodeBench 93.5，SWE Verified 80.6%
- **百万 Token 上下文**：1M 上下文窗口，轻松处理大型代码库
- **Max 推理模式**：开启后推理深度大幅提升，专为复杂编程任务优化

`x claude ds` 已经为你开箱即用地配置好了 Max 模式和 1M 上下文，无需手动调参。

## 快速上手

### 第一步：配置 DeepSeek API Key

在 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 获取 API Key 后，一行命令完成配置：

```bash
x deepseek --cfg apikey=<DeepSeek API Key>
```

### 第二步：启动 Claude Code

```bash
x claude ds
```

就这么简单。

## 常见问题（FAQ）

### Q: `x claude ds` 做了哪些配置？

`x claude ds` 会在后台自动完成三件事：

| 配置项 | 自动设定值 | 作用 |
|--------|-----------|------|
| 模型 | `deepseek-v4-pro[1m]` | 激活百万 Token 上下文 |
| 推理模式 | `max` | 启用最强推理能力 |
| 子代理模型 | `deepseek-v4-flash` | 轻量任务自动切换，兼顾速度与成本 |

`max` 模式会大幅增加推理深度，让模型在给出答案前进行更充分的思考。对于复杂算法、多文件重构、非平凡 Bug 修复等任务，`max` 模式的提升尤其显著。

### Q: 为什么 DeepSeek-V4-Pro + Max 模式是编程首选？

DeepSeek-V4-Pro 的 API 定价仅为国际主流模型的 1/5 到 1/10。对于需要频繁调用 AI 编程的开发者，长期使用可节省 80% 以上的费用。

### Q: 如何将 DeepSeek-V4-Pro 设为 Claude Code 的默认模型？

运行以下命令，会将 `x claude ds` 的 DeepSeek 配置写入 `~/.claude/settings.json`，之后每次输入 `claude` 命令都会自动使用 DeepSeek：

```bash
x claude use ds
```

### Q: 我需要手动开启 Max 模式或 1M 上下文吗？

不需要。`x claude ds` 默认使用 `deepseek-v4-pro[1m]` 模型并设置推理强度为 `max`，你什么都不用配置。

### Q: V4-Flash 和 V4-Pro 有什么区别？

| | V4-Pro | V4-Flash |
|---|---|---|
| 定位 | 旗舰，最强代码能力 | 轻量，极致性价比 |
| 总参数量 | 1.6T | 284B |
| 激活参数量 | 49B | 13B |
| 适用场景 | 复杂架构、大型重构 | 日常补全、简单问答 |

`x claude ds` 会将 V4-Pro 作为主模型，V4-Flash 作为子代理模型，兼顾性能与成本。
