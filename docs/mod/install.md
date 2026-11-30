---
url: /mod/install.md
---
# x install

跨平台安装器，查询并安装软件和 skill —— 支持交互式选择、CI/CD 自动最佳匹配、AI Agent 结构化输出


::: tip x i 是 x install 的简写，功能完全一样。
x i bun 等同于 x install bun。
:::

::: tip 探索安装的推荐路径：
1. x install --ls — 列出 install 模块收录的所有软件（支持 --tsv 输出）
2. x install — 不加参数，打开 fzf 交互界面，搜索浏览所有软件和 skill
3. x install &lt;软件名&gt; — 列出该软件的所有安装方法，交互选择
4. x install &lt;前缀&gt;/&lt;软件名&gt; — 前缀直达，跳过选择（如 brew/jq、best/bun）
:::

::: tip 前缀格式：包管理器/软件名
brew/jq、apt/git、npm/express、pip/httpie、cargo/ripgrep

sys/bun — 系统包管理器

best/jq — 自动选最佳方法

skill/anthropics/pptx — 通用 skill

clawhub/skill-vetter — clawhub.ai 平台 skill
:::

::: tip 非交互安装（CI、脚本）用 --best、--sys、--withtool：
x install --best bun — 按优先级自动选最佳方法

x install --sys bun — 用系统包管理器

x install --withtool brew bun — 用指定包管理器

x install --best --priority brew,apt bun — 自定义优先级

三个子命令都支持批量安装和 --printcmd（只打印不执行）：

x install --best --printcmd bun vim
:::

::: tip 安装 skill 用 skill/ 或 clawhub/ 前缀：
x install skill/anthropics/pptx

x install clawhub/skill-vetter

默认装到全局环境。版本控制和项目隔离用 x skill：https://x-cmd.com/mod/skill
:::

::: tip claude-code、openclaw 等 AI Agent 工作流：
1. x install --search &lt;关键词&gt; — 从 apt、brew、npm、skills.sh、clawhub.ai 聚合搜索
2. x install --printinfo &lt;软件&gt; — 查看详细信息和所有安装方法
3. x install --best --printcmd &lt;软件&gt; — 预览安装命令，确认后再执行

结果支持 --json、--tsv、--csv 输出。
:::

::: tip claude-code、openclaw 等 AI Agent 环境探测：
x install --env — 获取平台、架构、发行版等系统信息

x install --available-tool — 列出所有支持的包管理器

x install --available-tool --installed — 仅显示已安装的包管理器

两个子命令都支持 --json、--tsv、--csv 输出。
:::


## 例子

打开交互式界面，搜索、浏览并安装软件和 skill

```sh
x install
```

交互式选择并安装 bun 和 vim

```sh
x install bun vim
```

安装 skill（skill/* 或 clawhub/* 格式）

```sh
x install skill/anthropics/pptx clawhub/skill-vetter
```

自动选择最佳方式安装 bun

```sh
x install --best bun
```

优先使用 brew 安装 bun，其次 xpkg

```sh
x install --best --priority brew,xpkg bun
```

使用 brew 安装 vim 和 bun

```sh
x install --withtool brew vim bun
```

预览安装 bun 的最佳命令但不执行

```sh
x install --best --printcmd bun
```

预览 brew 安装 bun 的命令但不执行

```sh
x install --withtool brew --printcmd bun
```

打印 bun 的详细信息和所有安装方法

```sh
x install --printinfo bun
```

以 JSON 格式输出 bun 信息供 AI Agent 使用

```sh
x install --printinfo --json bun
```

渲染 jq 的最新项目评分卡（流行度、最近活动、scorecard）

```sh
x install --report jq
```

同时查看 jq 的安装方法和项目评分卡

```sh
x install --info jq
```

从多个软件源和 skill 平台搜索

```sh
x install --search ppt
```

打印当前系统环境信息

```sh
x install --env
```

列出 install 模块收录的所有软件

```sh
x install --ls
```

列出当前环境支持的所有包管理器

```sh
x install --available-tool
```

更新 x install 的资源文件

```sh
x install --update
```
## 介绍



install 是用于帮助用户快速安装各类软件的模块。它能帮助您快速查找到适配当前系统的软件安装命令，并运行安装命令安装软件。



该模块旨在简化软件安装命令的查询流程，使您不必在繁杂的网页中查找软件的安装命令，减少在浏览器与开发环境之间来回切换，以便能够更专注于开发。



## 主要特点


1. **简单明了**：直接给出软件的安装命令和来源，不参杂其他多余信息。
2. **快速**：安装命令的检索是在预定的 install 资源包中，而非通过网络。因此，不会受制于网络速度。
3. **全面**：对于指定软件，会给出尽可能多的安装方式，以尽可能满足不同的应用场景。同时 install 资源包也会定期维护更新。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x install --ls](/mod/install/--ls.md) | 列出 install 模块收录的所有软件 |
| [x install --report](/mod/install/--report.md) | 渲染软件的最新项目评分卡（流行度、最近活动、scorecard） |
| [x install --info](/mod/install/--info.md) | 同时打印软件的安装方法和项目评分卡 |
| [x install --fzf](/mod/install/--fzf.md) | 启用 install 模块的 fzf 交互式 UI |
| [x install --printinfo](/mod/install/--printinfo.md) | 打印软件的详细信息和所有安装方法（不执行） |
| [x install --printcmd](/mod/install/--printcmd.md) | 仅打印软件的安装命令（不执行） |
| [x install --available-tool](/mod/install/--available-tool.md) | 查询当前系统支持的包管理器 |
| [x install --run](/mod/install/--run.md) | 运行安装命令安装软件（默认交互式选择） |
| [x install --best](/mod/install/--best.md) | 根据优先级自动选择最佳安装方法 |
| [x install --sys](/mod/install/--sys.md) | 使用系统包管理器安装（brew、apt、dnf、apk 等） |
| [x install --withtool](/mod/install/--withtool.md) | 使用指定的包管理器安装 |
| [x install --search](/mod/install/--search.md) | [实验性功能] 从多个软件源和 skill 平台聚合搜索软件和 skill |
| [x install --env](/mod/install/--env.md) | 打印当前系统环境信息 |
| [x install --update](/mod/install/--update.md) | 更新索引信息 |
