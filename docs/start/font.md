---
url: /start/font.md
---

# 如何在不同平台上安装字体

许多现代终端工具和界面美化方案依赖额外的字体包来正确显示图标、符号或装饰性字符。常见场景包括：

- **增强文件列表显示**：如 `lsd` 等工具，通过文件类型图标提升可读性
- **美化终端提示符**：如 [starship](/mod/starship.md)、[ohmyposh](/mod/ohmyposh.md)、[x theme](/mod/theme.md) 等，依赖字体显示 Git 状态、小图标或其他装饰信息

这些工具通常使用 [Nerd Fonts](https://www.nerdfonts.com/) 项目提供的补丁字体。Nerd Fonts 包含常见字体（如 FiraCode、Hack、JetBrains Mono 等）的补丁版本，集成了 Powerline 和数千个图标。

::::ol
:::li 下载并安装字体
使用 `x font` 模块查找并下载字体：

```bash
# 启用 fzf 交互式 TUI 选择并下载字体
x font i

# 直接下载指定字体
x font install nerd/FiraCode
```

> 关于 `x font` 模块的更多详细内容，请参考相应的[专题文档](/mod/font/cookbook-1.md)。
:::

:::li 设置终端字体
将字体安装到系统后，还需要手动配置终端模拟器使用它。

**Windows Terminal**
1. 打开终端设置 --> 选择"默认值" --> 点击修改"外观" --> 在字样栏目选择你想使用的字体 --> 点击"保存"
   ![terminal_font.win](/image/start/terminal_font.win.1.webp)
2. 或者打开终端的 `settings.json`，将 `font.face` 设置为想使用的字体名称：
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

设置完成后，重新启动终端以确保字体生效。

**macOS Terminal**
1. 打开终端设置 --> 选择"描述文件" --> 点击"更改"字体 --> 在字样栏目选择你想使用的字体
   ![terminal_font.darwin](/image/start/terminal_font.darwin.1.webp)

设置完成后，重新启动终端以确保字体生效。

如果图标仍无法正常显示，请确认终端中已正确设置字体名称，或尝试更换其他 Nerd Font 衍生版本。
:::
::::

## FAQ

:::details 其他终端模拟器和代码编辑器如何配置字体？ {open}

更多终端模拟器和代码编辑器的配置方法，请参考相应的[专题文档](/mod/font/cookbook-2.md)。
:::
