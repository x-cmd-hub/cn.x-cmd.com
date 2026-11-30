---
url: /mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

使用 LLM 将内容自动分类到预定义的类别（--category 定义候选类别，参数 `-` 读取 stdin）


::: info classify 使用 LLM 将内容自动分类到预定义的类别中。
通过 --category &lt;名称&gt; &lt;描述&gt; 定义候选类别（可多次使用），

待分类内容可作为参数传入；选项区域的 `-`（或 `--pipe`，须出现在内容参数之前）表示从管道/标准输入读取，

若同时提供了参数内容，stdin 会作为 &lt;STDIN&gt; 块追加在后面。既没有参数内容也没有 `-` 时，报错退出。

输出两个部分：第一行为类别名，空行后是多行 markdown 理由。

若没有类别匹配，类别为 UNKNOWN，理由中按可能性顺序列出候选类别。
:::


## 例子

示例: 分类用户反馈

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

示例: 用 `-` 从管道传入内容

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## 使用

```sh
x agent classify [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-`, `--pipe` | 从管道/标准输入读取内容，作为 &lt;STDIN&gt; 块追加到参数内容之后（须放在内容参数之前） |
| `--category` | 定义候选类别：--category &lt;名称&gt; &lt;描述&gt;（可多次使用） |
