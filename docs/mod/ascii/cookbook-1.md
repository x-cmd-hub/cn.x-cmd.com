---
url: /mod/ascii/cookbook-1.md
---

# x ascii - ASCII 艺术与工具

`x ascii` 模块提供了一系列命令，用于处理 ASCII 相关的任务，包括查询 ASCII 码表、生成 ASCII 艺术字、将图片转换为 ASCII 艺术画、绘制 ASCII 折线图、渲染 Mermaid 图表以及模拟 ASCII 艺术烟花等。

## 查询 ASCII 码表

使用 `table` 子命令可以查询 ASCII 码表。该命令支持多种格式输出，并可以根据需要筛选特定字符范围的 ASCII 码。

::::ul
::: li 以 CSV 格式输出 ASCII 码表

```bash
# 以 CSV 格式输出 ASCII 码表
x ascii table --csv
```

:::
::: li 列出所有小写字母对应的 ASCII 码

```bash
# 列出所有小写字母对应的 ASCII 码
x ascii table lower
```

:::
::: li 返回 Ctrl-A 对应的 ASCII 码

```bash
# 返回 Ctrl-A 对应的 ASCII 码
x ascii table ^A
```

:::
::: li 返回 0x11 对应的 ASCII 码

```bash
# 返回 0x11 对应的 ASCII 码
x ascii table 0x11
```

:::
::::

## 生成 ASCII 艺术字

`cfonts` (或 `cfont`) 子命令可以将文本转换为 ASCII 艺术字。您可以自定义字体、颜色、背景色以及文本对齐方式等。

::::ul
::: li 将 `x-cmd` 转为 ASCII 艺术字

```bash
# 将 "x-cmd" 字符串转换为 ASCII 艺术字
x ascii cfont x-cmd
```

:::
::: li 渐变色 `red,blue`

```bash
# 将 "x-cmd" 字符串转换为 ASCII 艺术字并设置渐变色为红色和蓝色
x ascii cfont x-cmd -g red,blue
```

:::
::: li 背景色与居中对齐

```bash
# 将 "x-cmd" 字符串转换为 ASCII 艺术字，设置背景色为红色，并居中显示
x ascii cfont x-cmd -a center -b red
```

:::
::::

## 图片转 ASCII 艺术画

`imagec` 子命令使用 `ascii-image-converter` 将图片转换为 ASCII 艺术画。 你需要提供图片文件路径作为参数。

::::ul
::: li 图片转 ASCII 艺术画

```bash
# 将图片转换为 ASCII 艺术画 (将 <image_path> 替换为你的图片路径)
x ascii imagec <image_path>
```

:::
::::

::: tip
请将 `<image_path>` 替换为你的实际图片文件路径。支持常见图片格式如 PNG、JPG、GIF 等。
:::

## 绘制 ASCII 折线图

`graph` 子命令可以根据输入的数据绘制 ASCII 折线图。 输入数据通常为一列数值，例如通过 `seq` 命令生成。

::::ul
::: li 绘制简单 ASCII 折线图

```bash
# 绘制一个简单的 ASCII 折线图
seq 1 10 | x ascii graph
```

:::
::::

## 渲染 Mermaid 图表

`mermaid` 子命令允许在终端中渲染 Mermaid 图表。 你需要提供 Mermaid 代码作为输入。

::: tip
Mermaid 代码通常通过管道传递给命令，例如：
```bash
echo 'graph TD; A-->B;' | x ascii mermaid
```
:::

## 模拟 ASCII 艺术烟花

`firework` 子命令下载并运行 `firework-rs` 来模拟 ASCII 艺术烟花。 你可以选择不同的演示效果。

::::ul
::: li 使用 demo 1 显示 ASCII 烟花

```bash
# 使用 demo 1 显示 ASCII 艺术烟花
x ascii firework -d 1
```

:::
::::

::: warning
按 `esc` 键退出烟花程序
:::

## 总结

`x ascii` 模块提供了一套丰富的工具，可以帮助你轻松地创建和处理各种 ASCII 艺术作品。 从简单的 ASCII 码查询到复杂的图片转换和烟花模拟，该模块都提供了便捷的命令行接口。

请访问 [https://x-cmd.com/mod/ascii](https://x-cmd.com/mod/ascii) 获取更多信息。
