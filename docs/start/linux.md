---
url: /start/linux.md
---

# Linux 与 MacOS

🎯 本文档介绍如何在 `MacOS` 系统和 `Ubuntu`、`Debian`、`Fedora`、`Alpine` 等 Linux 发行版中安装 `x-cmd`。

安装成功后，欢迎阅读 [入门指南](/start/get-started.md) ~ 该指南将引导您快速掌握 x-cmd 的核心功能，包括自动补全、主题定制、模块管理和包管理。

## 在 Posix Shell 中安装

如果你使用的是 POSIX 兼容的 Shell（如 `bash`、`zsh`、`ash`、`dash`），可以直接运行以下命令完成安装。

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## 在非 Posix Shell 中安装

### 推荐方案

建议在系统 shell（例如 bash）上安装 x-cmd, 然后激活对目标 Non-Posix Shell 的支持：

```bash
# 先安装 x-cmd
eval "$(curl https://get.x-cmd.com)"

# 激活 fish 支持
x fish --setup

# 重新打开 fish, 以重新加载 rc 文件
fish
```

### 直接在 Non-Posix Shell 中安装

```bash
## 安装 x-cmd
curl https://get.x-cmd.com | sh -i

## 激活对 fish shell 的 x-cmd 支持
~/.x-cmd.root/bin/x-cmd fish --setup
```

### 相关 Shell 专题文档

- [fish](/start/fish.md)
- [elvish](/start/elvish.md)
- [nushell](/start/nushell.md)
- [xonsh](/start/xonsh.md)
- [tcsh](/start/tcsh.md)

## 在 Linux 容器环境安装

对于 `CentOS`、`Fedora` 以及预装了 `curl` 或 `wget` 的 Linux 发行版，可以直接使用上述方法安装。

### 精简容器环境的特殊处理

一些精简的 Linux 容器可能缺少必要工具：

- `Debian` 系容器（如 `Debian`、`Ubuntu`）通常默认不包含 `wget` 和 `curl`
- `Alpine` 容器虽内置 `wget`，但早期版本可能不支持 `https`

因此我们提供基于 `docker cp` 的安装方法:

```bash
# 方法 1: 运行新容器并安装 x-cmd
x docker run -x -it <container name or id>

# 方法 2: 为已有容器安装 x-cmd
x docker setup <container name or id>
```

- 参考：[docker 模块](/mod/docker.md)

## 通过 SSH 方式安装

:::warning
TODO: 待补充
:::
