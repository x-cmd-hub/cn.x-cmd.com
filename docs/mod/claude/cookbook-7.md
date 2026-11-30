---
url: /mod/claude/cookbook-7.md
---

# Claude Code 状态栏主题定制工具 - x claude stl 70+ 配色方案

使用 `x claude stl` 命令控制 Claude Code 终端界面最底部的状态栏（Status Line），打造属于你个人的 Claude Code 沉浸式开发环境。

- 📊 信息概览：状态栏不仅是装饰，更是仪表盘。它能实时展示当前模型、Token 消耗、工作路径及上下文状态，让你在编程时对环境信息一目了然。
- 🎨 风格定义：摆脱默认界面。通过切换 el、ice、dracula 等多种配色主题，让 Claude Code 融入你的终端配色方案。
- 🚀 快速切换：无需繁琐的配置文件，仅需一行命令即可在不同布局与风格间自由切换，满足不同场景下的审美需求。

## 默认主题（el）

如果你希望使用默认的 el (Elegant) 主题风格，可以直接运行 setup 命令。这通常是推荐的初始配置方式。

```bash
x claude stl setup
```

![1](/image/mod/claude.5_1.webp)

## 更多的主题

`x claude stl` 支持多种流行配色方案。使用 `--theme` 参数即可指定你喜欢的主题。

### Ice 主题

适合喜欢清爽、冷色调界面的用户。

```bash
x claude stl setup --theme ice
```

![2](/image/mod/claude.5_2.webp)

### Dracula 主题

经典的深色高对比度主题，适合长时间编程使用。

```bash
x claude stl setup --theme dracula
```

![3](/image/mod/claude.5_3.webp)

## 常见问题 (FAQ)

### Q1: 支持哪些主题？

`x claude stl` 目前内置了 70+ 种精心挑选的配色方案，涵盖了从经典的 Solarized、Monokai 到现代的 Dracula、Nord 等各种风格，足以满足绝大多数开发者的审美需求。

你无需记忆所有主题名称。输入 `x claude stl setup --theme` 后按下 TAB 键，即可查看并选择当前支持的所有主题列表。

### Q2: 修改主题后需要重启 Claude Code 吗？

不需要。x-cmd 旨在提供无缝的配置体验。通常情况下，运行命令并成功切换主题后，配置会立即生效。你无需中断当前的工作流或重启 Claude Code，新的状态栏风格会即时呈现在你的终端底部。

### Q3: 我可以完全自定义配色或布局吗？

当前版本暂未开放用户自定义功能。

目前的机制是基于预设的高质量主题库进行快速切换。如果你现有的主题库无法满足你的需求，或者你有特定的配色方案希望被收录，欢迎在[项目仓库提交 Issue 反馈](https://github.com/x-cmd/x-cmd)，我们会考虑在未来的更新中添加支持。
