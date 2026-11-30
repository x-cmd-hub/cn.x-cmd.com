---
url: /mod/openclaw.md
---
# x openclaw

OpenClaw 是一款你可以在自己设备上运行的个人 AI 助手。

本模块可以帮你一键式环境初始化，支持自动检测并安装 OpenClaw 及其所需的最新版本依赖环境。

Project: https://github.com/openclaw/openclaw

## 例子

安装 OpenClaw 及其所需的最新版本依赖环境。

```sh
x openclaw --install
```

配置 OpenClaw 接入企业微信

```sh
x openclaw --setup qywx
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x openclaw --install](/mod/openclaw/--install.md) | 安装 OpenClaw 及其所需的最新版本依赖环境。 |
| [x openclaw --uninstall](/mod/openclaw/--uninstall.md) | 卸载 OpenClaw，包括二进制文件、网关服务、配置文件和工作区。 |
| [x openclaw --setup](/mod/openclaw/--setup.md) | 快速配置 OpenClaw 的模型、聊天软件等。 |
| [x openclaw service](/mod/openclaw/service.md) | 管理 Gateway 服务 |
