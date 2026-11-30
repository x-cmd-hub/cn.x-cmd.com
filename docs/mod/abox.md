---
url: /mod/abox.md
---
# x abox

abox 是一个用于管理 AI Agent Docker 容器的命令行工具。

它提供了快速启动、停止、重启容器的能力，以及通过 tmux、ssh、exec 等方式与容器交互的功能。

适用于本地开发和测试 AI 编程代理（如 Claude Code、Codex、OpenCode）的场景。


::: tip 快速开始：
1. 启动容器：`x abox start`
2. 连接到容器，并打开 tmux 名为 claude 的会话：`x abox tmux :claude`
3. 停止容器：`x abox stop`
:::


## 例子

启动默认容器（无 SSH）

```sh
x abox start
```

启动容器并启用 SSH（随机密码）

```sh
x abox start --pass - --port 2222
```

使用 SSH 公钥启动命名容器

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

删除默认容器

```sh
x abox rm
```

列出所有 abox 容器

```sh
x abox ls
```

通过 tmux 连接到默认容器

```sh
x abox t
```

在容器中启动名为 claude 的 tmux 会话

```sh
x abox tmux :claude
```

停止默认容器

```sh
x abox stop
```

暂停默认容器

```sh
x abox pause
```

恢复默认容器

```sh
x abox resume
```

在默认容器中启动交互式 bash

```sh
x abox cmdi bash
```

清理所有 abox 容器和镜像

```sh
x abox clearall
```

确保 abox 镜像存在（缺失时自动重建）

```sh
x abox prepare
```

强制重建 abox 镜像（跳过缓存）

```sh
x abox rebuild
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x abox start](/mod/abox/start.md) | 启动一个新的 abox 容器 |
| [x abox stop](/mod/abox/stop.md) | 停止指定的 abox 容器 |
| [x abox restart](/mod/abox/restart.md) | 重启指定的 abox 容器 |
| [x abox pause](/mod/abox/pause.md) | 暂停指定的 abox 容器 |
| [x abox resume](/mod/abox/resume.md) | 恢复指定的 abox 容器 |
| [x abox rm](/mod/abox/rm.md) | 删除指定的 abox 容器 |
| [x abox ls](/mod/abox/ls.md) | 列出所有 abox 容器 |
| [x abox fz](/mod/abox/fz.md) | 使用 FZF 交互式选择 abox 容器 |
| [x abox tmux](/mod/abox/tmux.md) | 通过 tmux 连接到容器 |
| [x abox cmd](/mod/abox/cmd.md) | 在容器中执行命令（非交互式） |
| [x abox cmdi](/mod/abox/cmdi.md) | 在容器中执行命令（交互式） |
| [x abox login](/mod/abox/login.md) | 登录到容器（启动 bash） |
| [x abox clearall](/mod/abox/clearall.md) | 停止并删除所有 abox 容器和镜像 |
| [x abox prepare](/mod/abox/prepare.md) | 确保 abox 镜像存在，缺失时自动重建 |
| [x abox rebuild](/mod/abox/rebuild.md) | 从 ubuntu 基础镜像重建 abox 镜像，跳过缓存 |
