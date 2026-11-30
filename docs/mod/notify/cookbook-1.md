---
url: /mod/notify/cookbook-1.md
---

# 不只是发通知，还能让 AI Agent 主动提醒你

编译跑了大半天，切到别的窗口就忘了回来看结果；AI Agent 在后台吭哧吭哧干了几分钟，你不知道它干完了没有——这些问题，一条 `x notify` 命令就能解决。

`x notify` 是一个跨平台桌面通知工具，macOS、Linux、Windows / WSL 全平台可用。它会自动识别系统，调用对应的原生通知后端（osascript / notify-send / PowerShell），在任何场景下弹出一条系统通知。

但它的真正价值不止于此——**让 AI Agent 在任务完成时主动通知你**，这才是 `x notify` 的正确打开方式。

## 快速上手

### 发送基本通知

只需传入通知内容，标题默认为 `X-CMD Notify`：

```bash
x notify "build finished"
```

### 自定义通知标题

用 `--title`（或 `-t`）指定标题，让你的通知一眼就能辨认来源：

```bash
x notify --title "Build" "build finished"
```

### 使用自定义图标

Linux 和 Windows 上可以通过 `--icon`（或 `-i`）指定图标路径：

```bash
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## 让 AI Agent 使用通知

AI Agent 在执行长任务时，你不可能一直盯着终端。Agent 干完了就干完了，没有反馈回路——除非你主动去问。`x notify` 填补了这个缺口：让 Agent 在完成时弹一条系统通知，你切到任何窗口都能看到。

任何具备 Shell 执行能力的 AI Agent（OpenClaw、Claude Code、Cursor、Windsurf 等）都能直接调用 `x notify`，不需要额外配置。

### OpenClaw

在 OpenClaw 的 skill 定义末尾加上通知调用，任务完成后自动提醒：

```text
完成所有步骤后，执行以下命令发送通知：
x notify --title "OpenClaw" "任务 {task_name} 执行完毕"
```

### Claude Code

Claude Code 具备 Shell 工具权限，直接在对话中告诉它：

```text
生成本周的项目周报，完成后用 x notify 通知我
```

Claude Code 会在任务结束时自动执行 `x notify --title "X-CMD Notify" "周报已生成"`。

如果想更自动化，可以在 `CLAUDE.md` 中写入 hook 规则，让 Claude Code 在每次长任务完成后默认发送通知。也可以在 `/skill` 定义中内置通知逻辑。


## 常见问题（FAQ）

### Q: macOS 上 --icon 为什么不生效？

macOS 的 `osascript display notification` 不支持自定义图标参数，`--icon` 在 macOS 上会被忽略。该参数仅在 Linux（notify-send）和 Windows（PowerShell）上生效。

### Q: Linux 上提示 notify-send 未找到怎么办？

`notify-send` 属于 `libnotify` 包，按发行版安装即可：

- Ubuntu/Debian: `sudo apt install libnotify-bin`
- Fedora: `sudo dnf install libnotify`
- Arch: `sudo pacman -S libnotify`

### Q: 如何让 AI Agent（OpenClaw / Claude Code）发送通知？

在 Agent 的 prompt 或 skill 定义中直接写入 `x notify` 命令。Agent 有 Shell 工具权限时，会自动调用通知。典型用法：

```bash
# 串联方式
x claude -p "long task" && x notify --title "Agent" "done"

# 内嵌方式（写在 prompt 中）
任务完成后执行 x notify --title "Agent 任务" "任务已完成"
```

### Q: 消息中包含特殊字符（引号、反斜杠）怎么办？

不用管。`x notify` 会自动转义 `msg` 和 `title` 中的引号和反斜杠，适配各平台的通知接口。直接传入原始内容即可。

### Q: Windows WSL 下能正常使用吗？

可以。`x notify` 在 WSL 下通过 PowerShell 发送 Windows 原生通知，无需额外配置，开箱即用。
