---
url: /mod/ask.md
---
# x ask

向 AI 发送请求并获取回答。



特点：
- 过滤掉多余解释和思考过程，只输出纯净结果
- 支持代码生成、文本处理、问答等多种场景


::: tip 最佳实践：
1. 描述尽量具体，AI 直接给出结果
2. 如需代码，明确指定编程语言
3. 失败时会返回非零退出码，可配合脚本使用
:::


## 例子

示例: 向 AI 提问获取解释

```sh
x ask "What is quantum mechanics? Answer in one sentence."
```

示例: 生成 Python 代码

```sh
x ask "Write a Python one-liner that prints current timestamp"
```

示例: 生成 Conventional Commits 格式的提交信息

```sh
x ask "Generate a git commit message for 'fix: corrected typo in README'"

```

示例: 翻译文本，只输出译文

```sh
x ask "Translate 'hello world' into French, output translation only"
```

示例: 总结长文本为要点

```sh
x ask "Summarize the following text in 3 bullet points: ..."

```

## 使用

```sh
x ask
```