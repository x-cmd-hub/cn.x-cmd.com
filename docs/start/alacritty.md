---
url: /start/alacritty.md
---

# Alacritty - 一款快速、跨平台的 OpenGL 终端模拟器

**Alacritty** 是一款专为性能而生的终端模拟器，以**极简设计、极致速度**和**跨平台兼容性**为核心，广受开发者欢迎。它由 Rust 语言开发，采用 OpenGL 进行 GPU 加速渲染，在文本输出密集的场景中，依然能保持流畅滚动和响应。

相较于许多集成了标签页、远程连接、多窗格等复杂功能的终端，Alacritty 选择专注于**做一件事，并把它做到极致**：提供一个**快速、稳定、美观的终端体验**。如果你是命令行爱好者、系统管理员或程序员，并且希望拥有一个干净利落又极其高效的终端工具，Alacritty 是一个理想选择。

![alacritty.bat](/image/start/alacritty.bat.webp)

## 安装

Alacritty 在主流平台上均提供支持，用户可以选择官方构建的安装包，也可以根据需要从源码自行构建。

::::ul
:::li Windows
提供两种安装方式：

- **[安装版 (.msi)](https://github.com/alacritty/alacritty/releases)**：[Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — 点击即可自动安装，并在开始菜单中创建快捷方式
- **[便携版 (.exe)](https://github.com/alacritty/alacritty/releases)**：[Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — 适合放入 U 盘或无需安装的环境中运行
:::

:::li Linux
Alacritty 并未在所有发行版上提供预编译包，但可以从源码轻松构建：

1. 安装依赖（以 Ubuntu 为例）：
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. 安装 Rust 工具链：
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. 克隆源码并编译：
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

编译生成的二进制文件位于 `target/release/alacritty`。

👉 查看完整安装说明：[Linux 安装指南](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
官方提供 `.dmg` 安装包：[Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

下载后双击打开，将 **Alacritty** 拖入「应用程序」文件夹即可完成安装。

或者通过 Homebrew 安装：
```bash
brew install --cask alacritty
```
:::
::::

## 配置

Alacritty 采用 TOML 格式作为配置文件，具有清晰、易读、易修改的特点。用户可以通过配置文件自由调整字体样式、配色方案、键位绑定、光标样式、窗口行为等各项细节。

::::ul
:::li 配置文件位置
- Linux/macOS：`~/.config/alacritty/alacritty.toml`
- Windows：`%APPDATA%\alacritty\alacritty.toml`

首次启动后若未检测到配置文件，Alacritty 会使用内置默认值。
:::

:::li 字体配置示例
设置 Alacritty 使用 `FiraCode Nerd Font` 字体，字号为 14：

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

更多详尽的配置文档请见：[官方配置手册](https://alacritty.org/config-alacritty.html)
:::

:::li 搭配 X-CMD 使用
配置好字体后，使用 `x-cmd` 的 `theme` 模块一键切换主题风格：

```bash
x theme --app
```

![alacritty.theme.1](/image/start/alacritty.theme.1.webp)

也可以使用 `x-cmd` 集成的第三方美化工具，如 [Oh My Posh](/mod/ohmyposh.md) 和 [Starship](/mod/starship.md)：

![alacritty.theme.2](/image/start/alacritty.theme.2.webp)
:::
::::

## 项目资源

- GitHub 项目主页：[github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- 配色方案资源库：[alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
