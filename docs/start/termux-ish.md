---
url: /start/termux-ish.md
---

# 在 Termux 和 iSH 中安装 x-cmd

🎯 本文档介绍如何在 Android 的 Termux 和 iOS 的 iSH 环境中安装 `x-cmd`。

:::warning
`x-cmd` 对 Android 的 Termux 和 iOS 的 iSH 的支持仍在开发中。
:::

## 目标

启动这项工作的原因：

1. 具有挑战性
2. 部分用户已尝试并在相关 issue 中反馈问题
3. 这些环境存在更明显的性能问题，有助于更有效地评估和改进性能

与 BSD 系统类似，大多数使用 Shell 和 AWK 编写的功能和 TUI 程序都能正常运行。问题主要集中在某些二进制包的兼容性上。

## iOS 的 iSH

iSH 是一个在 iOS 上运行的 Linux shell 环境，可在 App Store 下载。

当前状态：
- `pkg` 安装存在问题
- 性能问题较为突出（即使在 iPhone 14 Pro 上）

<div grid="~ cols-2 gap-4">
    <img src="/image/start/ish-xls.webp" alt="x ls" class="rd" grid="col-start-1 col-span-2" />
    <img src="/image/start/ish-xpath.webp" alt="x path" class="rd" />
    <img src="/image/start/ish-xps.webp" alt="x ps" class="rd" />
</div>

## Android 的 Termux

Termux 是一个在 Android 上运行的 Linux shell 环境，可在 Google Play 商店下载。

关于适配 Termux 紧迫性的投票：[More Support on Termux ? | 需要针对 Termux 更多的支持吗 ?](https://github.com/x-cmd/x-cmd/discussions/218)
