---
url: /mod/claude/cookbook-12.md
---

# Claude Code 接入火山方舟 Coding Plan 教程

[火山方舟 Coding Plan](https://www.volcengine.com/activity/codingplan) 是字节跳动火山引擎推出的订阅制 AI 编程套餐：固定月费即可获得大量模型调用额度，官方标称用量可达 Claude Pro 套餐的数倍，并且兼容 Claude Code、Cursor、Cline 等主流编程工具。

`x claude doubao` 已经把接入所需的端点、Key、模型全部封装好，无需 Anthropic 账号，也不必手动编辑 `~/.claude/settings.json`，一行命令即可启动。

## 快速上手

### 第一步：开通 Coding Plan 并获取 API Key

::::ol
:::li 订阅 Coding Plan
访问 [火山方舟 Coding Plan](https://www.volcengine.com/activity/codingplan) 页面订阅套餐（Lite 套餐限时 9.9 元起）。
:::

:::li 创建 API Key
在 [火山方舟 API Key 管理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) 创建密钥。注意需要使用开通了 **Coding Plan** 的 Key。
:::
::::

### 第二步：配置 API Key

Coding Plan 使用独立的配置项 `codingapikey`（与普通按量计费的 `apikey` 区分）：

```bash
x doubao --cfg codingapikey=<你的 Coding Plan API Key>
```

也可以使用交互式向导一次性完成全部配置：

```bash
x doubao init
```

### 第三步：启动 Claude Code

```bash
x claude doubao
```

就这么简单。启动后所有对话、工具调用、子代理任务都会走火山方舟 Coding Plan，交互方式与原生 Claude Code 完全一致。

## 切换模型

Coding Plan 不止有豆包模型，一个套餐内可以切换多款主流编程模型：

| 模型 | 定位 |
|------|------|
| `doubao-seed-evolving` | 默认，Auto 智能调度，按任务自动选模 |
| `doubao-seed-2.1-pro` | 豆包旗舰编程模型 |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | 轻量高速，适合日常任务 |
| `deepseek-v4-pro` / `deepseek-v4-flash` | DeepSeek V4 系列 |
| `glm-5.3` / `glm-5.3-flash` | 智谱 GLM 系列 |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi 系列 |

切换模型只需修改 doubao 模块的 model 配置：

```bash
x doubao --cfg model=deepseek-v4-pro
```

下次执行 `x claude doubao` 即生效，无需重新填写 Key。

## 设为默认模型

如果希望直接输入 `claude` 命令时也默认走火山方舟，运行：

```bash
x claude use doubao
```

配置会写入 `~/.claude/settings.json`，之后每次启动 Claude Code 都会自动使用 Coding Plan。想恢复官方 Anthropic 接口，执行 `x claude unuse` 即可。

## 常见问题（FAQ）

### Q: 什么是火山方舟 Coding Plan？

它是火山引擎推出的订阅制 AI 编程服务：支付固定月费后获得大额度的模型调用配额，而不是按 Token 逐次计费。套餐聚合了豆包 Seed、DeepSeek、GLM、Kimi 等多款主流模型，并提供兼容 Anthropic API 的专用端点，因此 Claude Code 可以零改造接入。

### Q: 为什么配置的是 `codingapikey` 而不是 `apikey`？

火山方舟有两套互相独立的凭证：

- `apikey`：普通 API 密钥，走按量计费端点；
- `codingapikey`：Coding Plan 订阅密钥，走专用端点 `https://ark.cn-beijing.volces.com/api/coding`，从套餐配额中扣减。

`x claude doubao` 读取的是 `codingapikey`，配错成普通 Key 会鉴权失败。

### Q: `x claude doubao` 在背后做了哪些配置？

它会在本次启动中自动注入以下环境，不修改你的全局配置：

| 配置项 | 自动设定值 |
|--------|-----------|
| API 端点 | `https://ark.cn-beijing.volces.com/api/coding` |
| 主模型 | `doubao-seed-evolving`（可用 `x doubao --cfg model=` 覆盖） |
| 子代理模型 | 与主模型相同 |
| 推理强度 | `auto`（由 Auto 调度自动决定） |

### Q: 国内网络可以直接用吗？

可以。端点位于火山引擎北京区域（`ark.cn-beijing.volces.com`），国内直连，不需要代理，延迟稳定。

### Q: 如何确认当前用量或排查鉴权问题？

先检查 Key 是否已正确保存：

```bash
x doubao --cur codingapikey model
```

若提示未配置，重新执行 `x doubao --cfg codingapikey=<Key>`；若鉴权失败，请确认该 Key 所属账号已成功订阅 Coding Plan，而不是仅有按量计费额度。
