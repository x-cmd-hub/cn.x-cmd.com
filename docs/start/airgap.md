---
url: /start/airgap.md
---

# 内网离线安装

在没有外网访问的环境中安装 x-cmd，有两种方式：

- **方案一**：SSH 一键部署（外网机器已安装 x-cmd）
- **方案二**：安装包手动安装（外网未安装 x-cmd）

## 方案一：SSH 一键部署

如果你已经在使用 x-cmd，这是最快捷的方式。

::::ol
:::li 执行部署命令
从外网机器推送到内网目标机器：

```bash
x ssh setup user@hostname
```

命令会自动完成：打包 x-cmd 代码 → 通过 SSH/SCP 上传 → 执行安装 → 配置启动加载。
:::

:::li 验证安装
SSH 登录目标机器检查：

```bash
ssh user@hostname
x version
```
:::
::::

:::tip 前提条件
- 外网机器已安装 x-cmd
- 能通过 SSH 登录目标机器
- 传输的是代码包，**不包含**外网机器的自定义配置
:::

## 方案二：安装包手动安装

如果你还没有安装 x-cmd，或者无法 SSH 访问内网机器，可通过安装包部署。

::::ol
:::li 下载、传输并安装
在外网机器下载安装包，传输到内网后解压安装：

```bash
# 1. 在外网机器下载
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. 将 latest.tgz 传输到内网机器，然后解压安装
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li 验证安装
重新加载 shell 配置：

```bash
source ~/.bashrc
x version
```
:::
::::

## 方案对比

| 维度 | 方案一：SSH 一键部署 | 方案二：安装包手动安装 |
|------|---------------------|----------------------|
| 前提 | 外网机器**已安装** x-cmd | 外网机器**无需** x-cmd |
| 网络 | 需 SSH 通道 | 完全离线 |
| 步骤 | 一条命令 | 下载 → 传输 → 解压 → 安装 |
| 场景 | 可 SSH 访问的内网环境 | 完全隔离的空气墙环境 |

## 安装后的本地功能

内网环境中，以下功能完全可用：

::::ul
:::li Shell 体验增强
[theme](/mod/theme.md) 主题定制、智能 Tab 补全、语法高亮、历史记录增强、目录快速跳转
:::

:::li 文件与系统工具
文件列表增强（[ls](/mod/ls.md)）、路径操作（[path](/mod/path.md)）、进程查看（[ps](/mod/ps.md)）、磁盘使用（[df](/mod/df.md)）
:::

:::li 开发辅助
Git 增强（[git](/mod/git.md)）、Git 配置管理（[gitconfig](/mod/gitconfig.md)）、Git 钩子管理（[githook](/mod/githook.md)）、Docker 快捷操作（[docker](/mod/docker.md)）
:::

:::li AI 与本地大模型
本地 LLM 框架支持（[llmf](/mod/llmf.md)）——调用本地部署的开源模型
:::
::::

:::warning 受限功能
以下功能需要联网：
- 软件包安装（[env](/mod/env.md)、[install](/mod/install.md)）
:::

## 进一步阅读

- [模块上手指南](/mod/get-started.md) — 了解 x-cmd 模块系统
- [主题模块文档](/mod/theme.md) — 配置终端外观
- [LLMF 模块文档](/mod/llmf.md) — 本地 LLM 框架支持
