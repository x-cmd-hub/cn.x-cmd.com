---
url: /mod/codex/cookbook-2.md
---

# `x codex ds` - 无需 ChatGPT 账号！零门槛让 Codex 接入 DeepSeek AI 模型

DeepSeek V4 系列模型已经支持 OpenAI Responses API，Codex 可以直接把 DeepSeek 当作后端模型使用。如果你在国内网络环境遇到访问、延迟或费用问题，切换到 DeepSeek 会更稳定、成本更低。

## 获取 DeepSeek API Key

::::ol
:::li 注册并登录 DeepSeek 开放平台
访问 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 创建账号。
:::

:::li 创建 API Key
在 “API Keys” 页面生成新密钥。建议为不同项目创建不同 Key，方便管理与追踪用量。
:::
::::

## 启动 Codex 并接入 DeepSeek

配置好 Key 后，用 x-cmd 提供的快捷命令启动即可。

::::ol
:::li 通过 x-cmd 配置 DeepSeek
```bash
x deepseek init
# 或手动设置：x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li 启动 Codex
```bash
x codex ds
```
:::
::::

也可以直接通过环境变量启动：

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

`x codex ds` 默认使用 `deepseek-v4-flash` 模型，通过 DeepSeek 官方 `https://api.deepseek.com` 端点接入 Responses API。整个代理流程、命令行交互与原生 ChatGPT 模型几乎一致。

## 这和 DeepSeek 官方接入脚本有什么区别？

DeepSeek 官方接入教程通常要求直接修改 `~/.codex/config.toml` 以及 `models.json`，把 DeepSeek 模型和 provider 写进全局配置。这种方式能跑通，但有几点不便：

- **会改动已有配置**：如果 `~/.codex/config.toml` 里已经有自定义的 `model`、`provider`、权限策略、MCP、hooks 等，直接编辑可能破坏原有设置。
- **切换模型麻烦**：想切回 OpenAI 模型时，需要再次手动修改配置。

`x codex ds` 的做法是利用 Codex 的 `--config` 参数，把 DeepSeek 所需的配置作为**本次启动的覆盖项**传入：

- **不改全局配置**：只影响当前 Codex 进程，原来的 `config.toml`、`models.json` 保持原样。
- **OpenAI 与 DeepSeek 可共存**：平时正常启动 `x codex` 仍用 OpenAI 配置，需要 DeepSeek 时执行 `x codex ds`，退出后不影响原配置。

