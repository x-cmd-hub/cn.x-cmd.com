---
url: /mod/font/cookbook-1.md
---

# `x font` -- 字体安装与美化终端

我们经常在后台收到为何终端显示乱码、如何拥有诸如 Powerline 符号或各种编程图标的疑问。如果你也有这个困扰，那么，`x font` 模块就是为你而打造的。

`x font` 模块的本意是提供一种快速、便捷地安装 [Nerd Fonts](https://www.nerdfonts.com/) 和 [Noto Fonts](https://fonts.google.com/noto) 的方案。这个模块主要解决以下几个核心问题：

::::ul
:::li 自动化安装
帮助用户根据所需场景，自动识别并使用 `brew`、`apt` 或直接下载方式全局安装字体
:::

:::li 中国区优化
对于中国区用户，我们优选了安装方式和下载源，以避免了可能的网络问题，确保字体能够顺利下载和安装
:::

:::li 美化终端
通过安装包含大量图标字形的 Nerd Fonts，让你的终端、TUI 软件（如 Neovim、tmux、lazygit 等）以及各种提示符（如 Oh My Posh, Starship）能够正确显示各种图标和符号，告别"豆腐块"和乱码
:::
::::

## 告别乱码，拥抱美观终端

在现代的开发环境中，一个美观且功能强大的终端是提升效率和心情的关键。许多流行的终端工具、插件和主题（例如 Oh My Posh、Starship、Neovim 插件、Powerline 等）都依赖于特定的字体来显示各种图标、符号和连字。如果你的终端字体没有正确配置，你可能会看到：

::::ul
:::li 乱码或"豆腐块"
无法显示特定字符，显示为方框或问号
:::

:::li 图标缺失
提示符或工具中的漂亮图标无法显示
:::

:::li 排版不佳
代码连字（ligatures）无法生效，影响代码阅读体验
:::
::::

`x font` 就是为了解决这些问题而生。

## 什么是 Nerd Fonts？

![nerd-fonts](/image/mod/font.1_1.webp)

[Nerd Fonts](https://www.nerdfonts.com/) 是一个项目，它将流行的编程字体（如 Fira Code, JetBrains Mono, Hack, Cascadia Code 等）与大量的图标字形（glyphs）合并在一起。这些图标字形来源于多个流行的图标库，包括：

- **Font Awesome**
- **Devicons**
- **Octicons**
- **Powerline Symbols**
- **Material Design Icons**
- ...以及更多！

通过安装 Nerd Fonts，你的终端就能够显示这些丰富的图标，让你的命令行界面更加直观和美观。

## 什么是 Noto Fonts？

[Noto Fonts](https://fonts.google.com/noto) 是 Google 开发的一系列字体，旨在支持世界上所有的语言，消除"豆腐块"（即当字体不支持某个字符时出现的方框）。其中，**Noto Color Emoji** 字体对于在终端中正确显示全彩 Emoji 表情符号至关重要，尤其是在处理包含中文、日文、韩文等字符的文本时。

## `x font` 命令详解

`x font` 模块旨在简化字体安装过程，让你无需关心底层是 `brew` 还是 `apt`，也无需手动下载和解压。

### TLDR (快速上手)

启用 `fzf` 交互式 TUI 选择并下载字体

```sh
x font i
```

考虑到终端使用以及常用的 TUI 软件美化所需的图标和连字，我们推荐使用 **Fira Code Nerd Font**。

```sh
x font install nerd/FiraCode
# 或
x font nerd installl FiraCode
```

### 核心子命令

::::ul
:::li 安装字体 (`install` / `i`)
这是 `x font` 最常用的命令，用于安装指定的 Nerd Font。
```bash
x font install nerd/<font_name>
# 示例：
x font i nerd/FiraCode         # 安装 Fira Code Nerd Font (推荐)
x font i nerd/CascadiaCode     # 安装 CaskaydiaCove Nerd Font
x font i nerd/JetbrainsMono    # 安装 JetBrains Mono Nerd Font
x font i nerd/CascadiaCode     # 安装 Cascadia Code Nerd Font
```
`x font` 会自动检测你的操作系统并调选下载源，安装到对应系统的目录，并使用 `fc-cache` 刷新字体目录缓存
:::

:::li 列举 Nerd Fonts (`nerd` ls`)
如果你不确定有哪些 Nerd Fonts / `nerd 可供安装，可以使用此命令查看支持的列表。
```bash
x font nerd
## 或者
x font nerd ls
```
执行此命令会列出所有 Nerd Fonts，并启用 `fzf` 交互式 TUI 预览字体信息，选择字体进行下载
:::

:::li 获取帮助 (`-h` / `--help`)
忘记命令或想查看更多选项时，随时可以使用帮助命令。
```bash
x font -h
```
:::
::::

::: warning
安装字体到系统后，还需要应用字体到具体的终端和编辑器上。不同的编辑器有不同的配置方法
:::

## 注意

安装字体到系统后，<u>还需要应用字体到具体的终端和编辑器上</u>，不同的编辑器有不同的配置方法， 我们将部分方法收录， 请查看[下一章](/mod/font/cookbook-2.md).

## 常见问题与故障排除

::::ul
:::li 乱码或"豆腐块"
**原因：** 最常见的原因是终端模拟器没有配置使用 Nerd Fonts，或者安装的字体不是 Nerd Fonts 版本。
**解决方案：** 确保你已经通过 `x font` 安装了 Nerd Fonts，并且按照上述步骤正确配置了你的终端模拟器，选择了以 "Nerd Fonts" 结尾的字体名称。
:::

:::li 图标不显示
**原因：** 同上，终端未配置使用 Nerd Fonts，或者你使用的工具（如 Oh My Posh）配置的图标集与你安装的 Nerd Fonts 不完全匹配。
**解决方案：** 确认终端字体配置正确。如果仍有问题，检查你的工具配置，确保它使用的图标集在你的 Nerd Fonts 中有包含。
:::

:::li 网络问题导致下载失败
**原因：** 尽管 `x font` 对中国区网络进行了优化，但偶尔仍可能遇到网络波动。
**解决方案：** 尝试重新运行 `x font install` 命令。如果问题持续，可以检查你的网络连接，或者尝试手动从 [Nerd Fonts 官网](https://www.nerdfonts.com/font-downloads)下载字体文件并安装
:::
::::

## 推荐字体

::::ul
:::li Fira Code Nerd Font
**推荐理由：** 极佳的可读性，美观的连字（ligatures）特性（如 `->` 会显示为箭头），广泛的社区支持和应用。它是许多开发者首选的编程字体。
`x font nerd install FiraCode`
:::

:::li CaskaydiaCove Nerd Font
**推荐理由：** [Cascadia Code](https://github.com/microsoft/cascadia-code) 是微软专为开发者设计的等宽编程字体，也是 Windows Terminal 的默认字体，具备优良的可读性与美观性。Caskaydia Cove 则是在此基础上由 Nerd Fonts 项目进行重新打包，额外加入大量编程符号与图标。
`x font nerd install CascadiaCode`
:::

:::li JetBrains Mono Nerd Font
**推荐理由：** 专为开发者设计，拥有独特的字形和出色的可读性，同样支持连字，是另一个非常流行的选择。
`x font nerd install JetbrainsMono`
:::

:::li NotoSansM Nerd Font
**推荐理由：** 确保你的终端能够正确显示全彩的 Emoji 表情，避免出现黑白或缺失的 Emoji。
`x font nerd install Noto`
:::
::::

## 总结

`x font` 模块极大地简化了 Nerd Fonts 和 Noto Fonts 的安装过程，特别是为中国区用户解决了网络下载的痛点。通过简单的命令，你就可以为你的终端注入新的活力，告别乱码和缺失的图标，享受一个真正美观、高效的开发环境。

从现在开始，让你的终端也变得赏心悦目吧！
