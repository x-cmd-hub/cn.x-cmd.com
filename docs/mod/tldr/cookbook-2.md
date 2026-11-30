---
url: /mod/tldr/cookbook-2.md
---

# AI 时代的 tldr

如今，借助大语言模型（LLM）来查询、生成命令的方案已非常丰富。

例如，x-cmd 提供的 [co 模块 `alias ,=co`）](/mod/co.md) 或 [`@gemini`](/mod/gemini.md)，都可以实现智能命令生成：

```bash
, 创建 gitlab repo
```

```bash
@gemini 创建 gitlab repo
```

## 避免 LLM 幻觉，结合 TLDR 更可靠

对于部分冷门或复杂命令，LLM 可能会出现“幻觉”生成错误命令。这时，可以将 TLDR 的权威内容作为知识补充，提供给 LLM，提升生成准确性。

```bash
x tldr gh-issue | @gemini -p "创建所有 label 为 beginner 的 issue"
```

## 作为知识库，快速筛选和了解相关命令

TLDR 也是极佳的命令知识库。你可以用模糊搜索快速筛选和了解相关命令：

```bash
x tldr fz
```

## 借助搜索引擎，拓展模糊查找能力

还可以结合搜索引擎，进一步提升模糊查找体验：

```bash
x tldr bing
```
