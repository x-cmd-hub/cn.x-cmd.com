---
url: /mod/tmux.md
---
# x tmux

对 tmux 的常用操作进行封装与增强，提供更友好的命令接口与默认行为，简化会话（session）、窗口（window）和窗格（pane）的创建、管理与切换。


::: info 已继承 'tmux' 参数选项与指令.
可通过 `tmux --help` 命令查看更多信息.
:::

::: tip
不带参数或 `:session` 都走 quickenter —— 不存在自动创建，存在直接 attach。
:::


## 使用

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--setup` | 初始化 x-cmd tmux 配置（首次使用执行一次） |
| `--clear` | 从 ~/.tmux.conf 移除 x-cmd 引导行 |
| `--man` | 查看 tmux 手册 |
| `--runmain` | 把剩余参数原样透传给系统 tmux |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tmux :](/mod/tmux/:.md) | 快速进入 tmux 会话 (e.g `:<session>`) |
| [x tmux load](/mod/tmux/load.md) | 从 JSON/YAML 配置文件加载 tmux 布局（默认查找 ws.{yml,json} / tmux.{yml,json}） |
| [x tmux theme](/mod/tmux/theme.md) | tmux 主题管理（ls / use / unuse / current / --app） |
| [x tmux msg](/mod/tmux/msg.md) | 简写：原生 tmux 的 display-message |
| [x tmux pop](/mod/tmux/pop.md) | 简写：原生 tmux 的 display-popup |
| [x tmux src](/mod/tmux/src.md) | 简写：原生 tmux 的 source-file |
| [x tmux prompt](/mod/tmux/prompt.md) | 简写：原生 tmux 的 command-prompt |
| [x tmux confirm](/mod/tmux/confirm.md) | 简写：原生 tmux 的 confirm-before |
