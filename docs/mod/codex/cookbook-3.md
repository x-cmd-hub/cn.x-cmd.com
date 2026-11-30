---
url: /mod/codex/cookbook-3.md
---

# `x codex` 如何接入第三方模型

默认情况下，Codex 使用 OpenAI 的 ChatGPT 系列模型。对于国内用户，访问 ChatGPT 可能遇到网络或账号限制。`x codex` 模块提供了 `zhipu`、`kimi`、`siliconflow` 等子命令，让你把 Codex 切换到智谱、Kimi、SiliconFlow 等第三方国内模型，无需 VPN 或海外账号即可获得更快的响应与更稳定的访问。

下面分别说明各厂商的接入方式。

## 接入智谱 AI

智谱 AI 是国内领先的大模型提供商之一，GLM 系列模型（如 GLM-5.3）在代码生成、知识问答等任务上表现稳定。

### 获取智谱 API Key

::::ol
:::li 注册并登录智谱 AI 开放平台
访问[智谱 AI 开放平台](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) 创建账号。
:::

:::li 创建 API Key
在 “API Keys” 页面生成新密钥。建议为不同项目创建不同 Key，方便管理与追踪用量。
:::
::::

### 启动 Codex 并接入智谱

配置好 Key 后，用 x-cmd 提供的快捷命令启动即可。

::::ol
:::li 通过 x-cmd 配置智谱
```bash
x zhipu init
# 或手动设置：x zhipu --cfg apikey=”<your_api_key>”
```
:::

:::li 启动 Codex
```bash
x codex zhipu
```
:::
::::

也可以直接通过环境变量启动：

```bash
export ZHIPU_API_KEY=”<your_zhipu_api_key>”
x codex zhipu
```

## 接入 MiniMax

### 获取 MiniMax API Key

::::ol
:::li 访问 MiniMax 控制台
访问 [MiniMax 控制台](https://platform.minimaxi.com/user-center/basic-information/interface-key) 创建账号。
:::

:::li 创建 API Key
在账户设置中生成新密钥。
:::
::::

### 启动 Codex 并接入 MiniMax-M3

配置好 Key 后，用 x-cmd 提供的快捷命令启动即可。

::::ol
:::li 通过 x-cmd 配置 MiniMax
```bash
x minimax --cfg apikey=<apikey>
```
:::

:::li 启动 Codex
```bash
x codex minimax
```
:::
::::

也可以直接通过环境变量启动：

```bash
export MINIMAX_API_KEY=”<your_siliconflow_api_key>”
x codex minimax
```

配置完成后，Codex 将使用对应厂商的模型处理编程请求，交互方式与原生 ChatGPT 模型几乎一致，无需学习新的命令行操作。
