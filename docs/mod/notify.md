---
url: /mod/notify.md
---
# x notify

跨平台发送桌面通知，自动识别系统并使用对应原生通知后端（macOS、Linux、Windows / WSL）


::: tip
后端依赖：macOS 使用 osascript，Linux 使用 notify-send（需 libnotify），Windows / WSL 使用 PowerShell。
:::

::: tip
msg 与 title 中的引号和反斜杠会自动转义以适配各平台通知接口。
:::

::: tip
macOS 的 `display notification` 不支持自定义 icon，--icon 在 macOS 上会被忽略。
:::


## 例子

示例: 发送一条默认标题的通知

```sh
x notify "build finished"
```

示例: 自定义通知标题

```sh
x notify --title "Build" "build finished"
```

示例: Linux/Windows 上使用自定义图标

```sh
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## 使用

```sh
x notify <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 通知内容 |
