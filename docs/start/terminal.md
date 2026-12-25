---
url: /start/terminal.md
---

# 支持的 Terminal

x-cmd 是为跨平台命令行环境设计的工具，核心功能完全不依赖图形化组件或特定终端特性。只要终端模拟器兼容 VT100 标准，您就可以在其中使用 x-cmd 的主要命令，无需额外配置。

::::ul
:::li 基础功能无依赖
无论您使用的是 macOS 自带的 Terminal.app、Linux 的 tty 或 Windows 的 PowerShell 窗口，x-cmd 都能在这些环境下运行其基础命令。
:::

:::li 图标与字符支持
某些模块或集成的第三方工具（如 `x theme`、`lsd`、`starship` 等）使用图标提升用户体验，依赖 [Nerd Fonts](/start/font.md) 等特殊字体。如果终端未正确配置，图标可能显示为乱码或问号。

建议安装并启用包含图标扩展的字体（[字体配置](/start/font.md)），这对以下工具尤为重要：
- **文件列表工具**：如 [lsd](/pkg/lsd.md)，使用图标区分目录、文件、符号链接
- **终端提示符主题**：如 [x theme](/mod/theme.md)、[starship](/mod/starship.md)、[ohmyposh](/mod/ohmyposh.md)
:::

:::li 图像显示支持
x-cmd 兼容可在终端内直接预览图片的工具（例如 [yazi](/pkg/yazi.md)），这类工具依赖终端支持 **Sixel 图形协议** 或类似图形扩展。

目前并非所有终端都支持 Sixel，建议使用支持图像显示的终端以启用此类高级功能。
:::
::::

## 第三方终端

以下是我们测试过的一些流行的第三方终端模拟器：

| Terminal  | 平台                  | Sixel 图像支持  | 备注说明                        |
|-----------|----------------------|----------------|--------------------------------|
| Alacritty | Linux, macOS, Windows| ❓ 未知         | 快速、轻量，但不支持图像显示        |
| Ghostty   | Linux, macOS, Windows| ❓ 未知         | 仍在开发中，现代化设计            |
| Tabby     | Linux, macOS, Windows| ✅ 支持         | 跨平台美观，可启用图像预览        |
| Terminus  | Linux, macOS, Windows| ❓ 未知         | Electron 构建，界面友好            |
| Kitty     | Linux, macOS         | ⚠ 非 Sixel，但支持图像            | 采用自有图像协议，不兼容 Sixel     |

系统自带的终端（如 macOS 的 Terminal.app 或 Linux 发行版自带的终端）通常优先考虑稳定性，可能在高级功能（如图形显示）方面有所欠缺。因此，许多用户选择功能更丰富的第三方终端。

我们欢迎各种优秀的终端方案，无论是开源、商业还是闭源。如果您有好的推荐，欢迎在 [GitHub Discussion #224](https://github.com/x-cmd/x-cmd/discussions/224) 中分享。

## FAQ

:::details Windows 用户遇到显示兼容性问题怎么办？ {open}

Windows Terminal 在某些特定场景下（例如在 `git-bash` 环境中使用 `tmux` 或 `fzf` 等工具时）可能存在显示兼容性问题。如果遇到此类问题，可以考虑本页推荐的支持 Windows 的第三方终端来避开该问题。
:::

在选择终端时，建议结合功能需求与个人偏好进行权衡。x-cmd 致力于提供广泛兼容性，并持续适配主流终端的发展趋势。
