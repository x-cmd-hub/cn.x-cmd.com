---
url: /mod/aider.md
---
# x aider

Aider 是由 Aider-AI 团队开源的 AI 编程工具，它以 命令行/终端为主界面，无需复杂图形界面即可与大型语言模型 (LLM) 搭档编程。

开箱即用地支持 Claude 3.7 Sonnet、DeepSeek R1、Chat V3、OpenAI o1、o3-mini、GPT-4o 等主流模型，还可连接本地或兼容 API 的任意 LLM。它会自动对整个 Git 仓库生成代码结构地图，从而在多个文件间理解上下文并执行连贯修改。Aider 同时支持超过 100 种编程语言，可自动生成语义化的 Git 提交信息并执行提交；支持语音输入（Voice-to-Code）、嵌入截图/网页内容、自动 lint 与测试，适合开发者在本地 workflow 中实现"AI Pair-Programming"。

项目地址: https://github.com/Aider-AI/aider


::: tip Aider 需要在 Git 仓库中运行才能发挥最佳效果。
使用语音输入功能需要安装额外的语音依赖。
:::


## 例子

启动交互式 AI Pair-Programming 模式

```sh
x aider
```

## 使用

```sh
x aider
```