---
url: /start/ai-llm.md
---

# AI/LLM 方面的工作

x-cmd 致力于以至简方式引入 AI/LLM 的能力，以提升用户的工作效率。


## 本地模型与各厂家模型相得益彰，各显所长

1. 我们以一致的方式封装了 各 LLM 服务 CLI，用户可无缝地采用 `@gpt` 、`@gpt4` 、`@gpt`、 `@gemini`、 `@o` (ollama) ，联合当前 shell 环境（变量，文件），与 LLM 进行对话。
2. 我们认为，本地 LLM 可以保护好隐私，可与云端 LLM 相得益彰；我们的解决方案是以本地 LLM 与 云端 LLM 的无缝交互，各显所长的方式来构建。
3. 在本地模型服务上，我们着重支持 [ollama](https://ollama.ai)；基于实际使用的经验，我们对 `ls`（查看本地下载模型）, `la`( 查看可用模型列表), `run`，`pull` 作了增强；另外基于 ollama api，我们同样作为封装，在此之上实现了与 openai、gemini、mistral、moonshot 模块一致的接口。


这里是关于 gemini, ollama, gpt-4o 交互完成任务的演示。

## AI 应用模块

我们着重提升 LLM 在 命令行使用上的体验，协助用户在 LLM 加持下 更高效地完成任务:

1. [co 模块 -- copilot](https://x-cmd.com/mod/co): x-cmd 将对所有可以进行 LLM 增强的 传统命令进行增强，我们将增加 prompt 以减少 LLM 幻觉，最终目标是可以使其 llama 3 8B 等同等模型下 可以在大部分场景下根据用户的自然语言正确生成命令。
2. 所有命令行的结果都可以 pipe 到实现 chat 接口的 LLM CLI -- @o ( [ollama](/mod/ollama.md) ), @gpt( [openai](/mod/openai.md), gpt3.5 ), @gpt4 ( [openai](/mod/openai.md) gpt4 ), @gemini( [gemini](/mod/gemini.md) ) -- 或根据用户提示生成文本，或启动聊天，对结果进行探讨。
3. x-cmd 会充分发挥 LLM 的能力，提供一些 诸如 翻译( tran ), 写作( [writer](/mod/writer.md) ) , 本地图片转文字( llava )， 本地音频转文字 ( [whisper](/mod/whisper.md) ) 等 LLM 应用模块。

开发中，敬请关注:

1. 每个领域都可以量体裁衣，得益于 x-cmd 的 shell 易于粘合和扩展的本质，我们将利用x-cmd 模块机制，用 LLM Agent 技术来扩展传统命令的功能。
2. x-cmd 将利用其 500+ 的 开源 pkg，为 LLM 注入更多的行动力。


这里是关于 co 和 tran 的尝试


## 相关的 [AI/LLM 模块](/mod/llmf.md)

- API Client:
  - [openai](/mod/openai.md): OpenAI Webservice 客户端
  - [gemini](/mod/gemini.md): Gemini Webservice 客户端
  - [mistral](/mod/mistral.md): Mistral Webservice 客户端
  - [moonshot](/mod/moonshot.md): Moonshot Webservice 客户端
  - [jina](/mod/jina.md): Jina Webservice 客户端

- 本地模型及应用模块:
  - [ollama](/mod/ollama.md): Ollama CLI 增强（ ls, la, run, pull 交互增强 ） 以及 Webservice 客户端
  - [llmf](/mod/llmf.md): 该模块提供本地模型的管理，并提供了 llamacpp 系的 api webservice 客户端
  - llava
  - [whisper](/mod/whisper.md)：本地 AI 语音识别

- 应用:
  - tran: 适用多种格式和批处理环境下的翻译模块 ( TODO )
  - txt: 通过命令行管理文本内容
  - md: 通过语法高亮显示，更优雅地预览 Markdown 文档。 ( TODO )
  - chat: Chatgpt 的命令行工具
  - coco: coco 提供了代码相关的操作; 我们的语言模块提供 `,` 和 `,,` 支持
  - co: copilot 的缩写，生成用于可在本地执行的 shell 命令，尽量一行代码

## 相关的[AI/LLM 包](/pkg/whispercpp.md)

- [how2](/pkg/how2.md): how2 是一个在 Unix shell 中找到执行某项任务的最简单法的工具。
- [catai](/pkg/catai.md): CatAI 是一个基于 TypeScript 开发的命令行的软件，它允许用户在计算机上通过聊天界面运行 GGUF（Generalized Galerkin Unstructured Finite element）模型。
- [whispercpp](/pkg/whispercpp.md): whisper.cpp 是一个用 C/C++ 编写的轻量级智能语音识别库，是基于 OpenAI 的 Whisper 模型的移植版本，旨在通过深度学习模型实现音频转文字功能。
- llamafile:

## TODO

当前出现的 AI 类软件实在太多，我们很难全部集成到 pkg 上。这里先将未集成的 AI 工具列出，用户也可以参考:

- [LocalAI](https://localai.io/basics/getting_started/)

