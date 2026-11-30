---
url: /mod/xq/cookbook-1.md
---

# xq - 你的XML和HTML瑞士军刀

在处理XML和HTML数据时，常常会遇到格式杂乱、难以提取特定信息等难题。xq，这款强大的命令行工具，就像你的瑞士军刀一样，能帮你轻松应对各种挑战！它能格式化凌乱的代码，精准提取所需数据，甚至还能将数据转换成易于使用的JSON格式。让我们一起快速上手，体验xq的强大功能吧！

`x xq` 模块会自动为你准备好xq工具，并提供交互式repl等便捷功能。

## 格式化XML和HTML：让代码赏心悦目

xq最令人称道的功能之一就是它强大的格式化能力。它能将杂乱无章的XML和HTML代码变得井然有序，提高可读性和可维护性。

**格式化XML文件：**

只需一条简单的命令：

```bash
x xq <你的XML文件路径>
```

将`<你的XML文件路径>`替换成你的XML文件路径即可。xq会自动帮你美化XML代码，并以清晰的格式显示出来。

**格式化HTML文件：**

对于HTML文件，只需添加`-m`参数：

```bash
x xq -m <你的HTML文件路径>
```

同样，将`<你的HTML文件路径>`替换成你的HTML文件路径。

**处理管道中的XML数据：**

如果你的XML数据来自管道，例如：

```bash
x html testdata 301 | x xq
```

xq也能完美处理，直接将管道输出的XML数据格式化。

## XPath和CSS选择器：精准提取所需数据

xq的真正威力在于它强大的数据提取能力。你可以使用XPath和CSS选择器，像外科医生一样精准地提取目标数据。

**XPath选择器：**

- 提取所有名为"body"的节点的文本内容：

```bash
x html testdata 301 | x xq -x "//body"
```

- 提取所有"h1"节点的"code"属性的值：

```bash
x html testdata 301 | x xq -x "//h1/@code"
```

**CSS选择器：**

- 使用CSS选择器"body > center"提取内容：

```bash
x html testdata 301 | x xq -q "body > center"
```

- 提取匹配CSS选择器"head > center"的节点的"attr"属性的值：

```bash
x html testdata 301 | x xq -q "head > center" -a attr
```

- 提取包含标签的"head"节点内容：

```bash
x html testdata 301 | x xq -n -q "head"
```

## JSON输出：与其他工具无缝衔接

xq不仅能提取数据，还能将提取的数据转换成JSON格式，方便你与其他工具和工作流程无缝衔接。

```bash
x html testdata 301 | x xq -j
```

这条命令会将处理后的XML/HTML数据转换成JSON结构。你可以使用`--compact`和`-d`（设置最大深度）等选项来调整JSON输出的格式。

## 高级选项：掌控细节

xq还提供一些高级选项，让你能更精细地控制它的行为：

- `-c|--color`:  启用彩色输出，让结果更醒目。
- `--no-color`: 禁用彩色输出。
- `--indent <number>`: 设置缩进空格数，控制代码的排版。
- `--tab`: 使用制表符进行缩进。
- `-e|--extract <selector>`: 提取单个节点，更精准地定位目标数据。

::: tip
xq 支持 XPath 和 CSS 选择器，可以精准提取 XML/HTML 中的数据
:::

## 总结：告别XML/HTML处理难题

xq是一款功能强大、灵活易用的XML和HTML处理工具。它集格式化、数据提取和JSON转换于一身，是每个开发者和数据科学家的得力助手。赶快动手试试这些示例，探索xq的更多功能，告别XML/HTML处理的烦恼吧！
