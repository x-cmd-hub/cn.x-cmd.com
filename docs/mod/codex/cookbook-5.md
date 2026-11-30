---
url: /mod/codex/cookbook-5.md
---

# `x codex doubao` - 无需 ChatGPT 账号，让 Codex 接入火山方舟 Coding Plan

`x codex doubao` 通过火山方舟 Coding Plan 启动 Codex：不需要 ChatGPT 账号，也不会修改 `~/.codex/config.toml`。

## 快速开始

```bash
x doubao --cfg codingapikey=<你的 Coding Plan API Key>
x codex doubao
```

还没有 Key：先订阅[火山方舟 Coding Plan](https://www.volcengine.com/activity/codingplan)，再到 [API Key 管理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) 创建 Key。套餐购买后即可使用，不需要单独创建模型或接入点。这里要保存的是 Coding Plan 订阅密钥 `codingapikey`，不是普通按量计费的 `apikey`。

首次运行 `x codex doubao` 时，x-cmd 会自动安装 Codex。启动后的对话、命令审批和沙箱策略与原生 Codex 一致。

不想把 Key 保存到配置文件时，可以用环境变量临时传入：

```bash
export DOUBAO_API_KEY="<你的 Coding Plan API Key>"
x codex doubao
```

偏好交互式配置时，也可以运行 `x doubao init` 填写 Key、模型和代理。

默认模型是 `doubao-seed-evolving`，请求走 Coding Plan 专用的 Responses API 端点。

## 切换模型

Coding Plan 套餐内包含多家主流编程模型，可以随时切换：

| 模型 | 定位 |
|------|------|
| `doubao-seed-evolving` | 默认，Auto 智能调度，按任务自动选模 |
| `doubao-seed-2.1-pro` | 豆包旗舰编程模型 |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | 轻量高速，适合日常任务 |
| `deepseek-v4-pro` / `deepseek-v4-flash` / `deepseek-v4.1-flash` | DeepSeek V4 系列 |
| `glm-5.3` / `glm-5.3-flash` | 智谱 GLM 系列 |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi 系列 |

切换模型只需修改 doubao 模块的 `model` 配置：

```bash
x doubao --cfg model=deepseek-v4-pro
```

Key 不需要重新填写，下次执行 `x codex doubao` 即生效。想确认当前保存的配置，可以运行：

```bash
x doubao --cfg cat
```

## 给 Codex 传递额外参数

`x codex doubao` 后面的参数会原样传给 `codex` 命令，所以平时给 Codex 加的参数都能继续用：

```bash
# 自动执行模式：命令失败时才请求人工确认
x codex doubao --full-auto

# 非交互式执行单次任务
x codex doubao exec "给这个仓库的工具函数补上单元测试"
```

## 常见问题

:::details 什么是火山方舟 Coding Plan？ {open}

火山引擎推出的订阅制 AI 编程服务：支付固定月费后获得大额度的模型调用配额，而不是按 Token 逐次计费。套餐聚合了豆包 Seed、DeepSeek、GLM、Kimi 等多款主流编程模型，并提供兼容 OpenAI Responses 协议的专用端点，Codex CLI 可以零改造接入。
:::

:::details 为什么配置的是 `codingapikey` 而不是 `apikey`？ {open}

火山方舟有两套互相独立的凭证：`apikey` 是普通 API 密钥，走按量计费端点 `https://ark.cn-beijing.volces.com/api/v3`；`codingapikey` 是 Coding Plan 订阅密钥，走专用端点 `https://ark.cn-beijing.volces.com/api/coding/v3`，调用从套餐配额中扣减。`x codex doubao` 读取的是 `codingapikey`，配成普通 Key 会鉴权失败。
:::

:::details 默认使用什么模型？如何切换？ {open}

默认使用 `doubao-seed-evolving`，即方舟的 Auto 智能调度模型，会根据任务自动选择合适的底层模型。运行 `x doubao --cfg model=<模型名>` 即可切换，例如 `x doubao --cfg model=deepseek-v4-pro`，下次启动 `x codex doubao` 时生效。
:::

:::details 需要 ChatGPT 账号吗？国内网络能直连吗？ {open}

不需要 ChatGPT 账号。`x codex doubao` 启动时强制走 API Key 鉴权，有 Coding Plan 的密钥就能使用。端点 `ark.cn-beijing.volces.com` 位于火山引擎北京区域，国内网络直连即可，不需要代理。
:::

:::details 启动后报鉴权失败怎么排查？ {open}

先执行 `x doubao --cfg cat` 确认 `codingapikey` 和 `model` 已正确保存；再确认这个 Key 所属的账号已经订阅 Coding Plan，普通按量计费 Key 无法使用套餐端点；最后确认没有把端点改成 `https://ark.cn-beijing.volces.com/api/v3`，该端点不消耗套餐额度。
:::

:::details `x codex doubao` 和 `x codex ds` 有什么区别？ {open}

`x codex ds` 接入 DeepSeek 官方 API（`api.deepseek.com`），费用走 DeepSeek 账户；`x codex doubao` 接入火山方舟 Coding Plan，调用从订阅套餐配额中扣减，而且套餐内还能切换 GLM、Kimi 等其他模型。两者都通过 `--config` 覆盖启动，不会互相影响。
:::

:::details 和手动编辑 `config.toml` 有什么区别？ {open}

火山引擎[官方接入文档](https://www.volcengine.com/docs/82379/2556056)的手动方式需要把 `model_provider`、`base_url`、`wire_api` 等写入 `~/.codex/config.toml`，切换回 ChatGPT 或 DeepSeek 时还要再改。`x codex doubao` 通过 `--config` 只在本次启动注入 Coding Plan 的端点、模型和 `DOUBAO_API_KEY`，退出后不影响 Codex 全局配置，也能和 `x codex`、[`x codex ds`](/mod/codex/cookbook-2.md) 共存。
:::
