---
url: /mod/openclaw/cookbook-1.md
---

# 快速安装 openclaw

::: info 项目热度
OpenClaw 是 2026 年最火爆的开源 AI Agent 项目之一，GitHub 已收获 **230K+ Stars**，被誉为"开源史上增长最快的 AI 项目"。
:::

::: danger
⚠️ 安全提示
OpenClaw 是一个强大的 AI Agent（智能体）平台，具备执行复杂任务的能力。为防止智能体失控或持续运行，X-CMD 提供了"最后手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

该工具可作为"紧急制动"手段，可执行以下操作：
- 强制熔断：立即终止所有相关的智能体进程；
- 数据保全：归档智能体的记忆数据；
- 彻底清理：清除原始运行目录，根除其自动恢复运行的风险。

相关阅读：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 发布 0.7.15，一句命令杀死所有运行的 Agent](https://x-cmd.com/blog/260201)
:::

## 先睹为快

```bash
# 如果你没有安装 x-cmd , 请完成此条命令
eval "$(curl https://get.x-cmd.com)"

# 如果你在 macOS，但没有 brew, 可以先安装 brew
x install brew

# 安装 openclaw, 以及常用 skills 所需的命令和环境的最新版本
x openclaw --install
```

## 详细解释

### 如果你没有安装 x-cmd, 只需要打开你的终端:

x-cmd 是一个一站式的命令行工具集，其强大的功能可以为人类用户和AI共同使用。它还简化了很多工具的安装方法。

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
如果你仍不知道如何安装，请参考 https://x-cmd.com/start
:::

注意，你可能需要较新的 x-cmd 才有 openclaw 模块，请运行

```bash
x upgrade beta
```

### 安装 OpenClaw

为了更好使用 OpenClaw，我们打造了 openclaw 模块。用户可以一键安装使用:

```bash
x openclaw --install
```

![openclaw-install](/image/mod/openclaw.1_1.webp)

::: warning
这个命令除了安装 openclaw 之外，还会安装运行 openclaw 所需要的常用命令工具，如收发工具，等等。另外，如果你在 macOS，还会调用 brew 安装 macOS 平台特有的工具
:::

如果你没有 brew，可以运行 `x i brew` 来快速安装 brew

![install-brew](/image/mod/openclaw.1_2.webp)

## 下一步 -- 配置

::: info
放心，这也很简单，只是需要更多的耐心
:::
