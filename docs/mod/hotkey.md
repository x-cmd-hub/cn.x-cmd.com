---
url: /mod/hotkey.md
---
# x hotkey

为 Bash/Zsh 绑定实用快捷键部件



  co (Ctrl+X):          命令找不到时让 AI 帮你解决

  fzf-history (Ctrl+R): 用 FZF 模糊搜索历史命令

  fzf-file (Ctrl+T):    用 FZF 交互式搜索文件

  fzf-cd (Alt+C):       用 FZF 快速跳转目录


::: tip
仅支持 Bash 和 Zsh 环境
:::


## 例子

临时试用 co 部件，按 Ctrl+X 让 AI 帮你处理命令

```sh
x hotkey try co
```

永久启用多个快捷键，Ctrl+R 搜历史、Ctrl+T 搜文件、Alt+C 跳转目录

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

移除 fzf-cd 开机启动，当前仍可用，重开 shell 后 Alt+C 失效

```sh
x hotkey unuse fzf-cd
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hotkey try](/mod/hotkey/try.md) | 临时试用快捷键，重开 shell 后失效 |
| [x hotkey use](/mod/hotkey/use.md) | 永久启用快捷键 |
| [x hotkey unuse](/mod/hotkey/unuse.md) | 从启动列表移除快捷键（当前会话仍有效，重开 shell 后失效） |
| [x hotkey co](/mod/hotkey/co.md) | AI 助手部件配置 |
