---
url: /mod/eget/cookbook-1.md
---
# 2026 最该装的几个开源 AI 工具，我用 x eget 全装上了

2026 年了，AI 写代码的工具越来越多了——Claude Code、Codex CLI、OpenCode 这些，已经成了很多开发者的日常。工具是好工具，但用久了会发现一些新问题：token 烧得太快、同时开几个 agent 管不过来、不知道哪个 agent 在干什么。下面我们聊聊专门解决这些痛点的工具：

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```

## rtk：每个用 AI 写代码的人都应该装

[rtk-ai/rtk](https://github.com/rtk-ai/rtk)，6.8 万 star。

```bash
x eget use rtk
```

简单说，它是一个 CLI 代理——夹在你的 AI agent 和 shell 之间，把命令输出压缩后再送给大模型。

举个例子，你在 Claude Code 里让它帮你排查一个 bug，它可能会反复跑 `ls`、`cat`、`grep`、`git diff`、`cargo test` 这些命令。每次命令的输出都会塞进上下文窗口，而大部分输出其实对大模型来说是冗余的。rtk 会智能过滤和压缩这些输出，官方给的数据是省 60%–90% 的 token。

我自己用的感受是，**token 省多少倒在其次，关键是响应变快了**。上下文窗口没那么拥挤之后，agent 的回复明显更快，也不容易在中途"忘记"前面的上下文。尤其是改 Rust 项目的时候，`cargo test` 的错误日志动辄几百行，rtk 压缩后只保留真正有用的那部分，效果很明显。

它是一个 Rust 写的单二进制文件，开销不到 10ms，支持 100 多种命令的过滤规则，基本覆盖了日常开发会用到的大部分 CLI 工具。

## abtop：你的 agent 们在干什么，看一眼就知道

[graykode/abtop](https://github.com/graykode/abtop)，3200+ star。

```bash
x eget use abtop
```

如果你用过 btop 或者 htop，打开 abtop 的界面应该会很亲切——同样的 TUI 风格，只不过它监控的不是系统进程，而是你的 AI agent 会话。

它能自动发现本机正在运行的 Claude Code、Codex CLI 和 OpenCode 会话，然后实时显示每个 agent 的 token 用量、上下文窗口剩余比例、速率限制状态、子进程和占用的端口。

我最初装它是因为同时开了三个 Claude Code 窗口——一个在改后端、一个在写前端、还有一个在修 CI 配置。切来切去很快就搞不清哪个在等我的输入、哪个卡在速率限制了、哪个已经跑完了。abtop 把所有这些信息汇总在一屏里，agent 状态一目了然：工作中、等待输入、被限流、已完成。

## herdr：给 AI agent 用的 tmux

[ogulcancelik/herdr](https://github.com/ogulcancelik/herdr)，1 万+ star。

```bash
x eget use ogulcancelik/herdr
```

如果说 abtop 是帮你"看到"所有 agent，那 herdr 就是帮你"管好"它们。它是一个终端里的 agent 多路复用器——你可以把它理解成 tmux 的 agent 版本。

每个 agent 跑在自己的真实终端面板里（不是模拟的伪终端，所以即使全屏 TUI 也能正确渲染），侧边栏按 🔴 阻塞 / 🟡 工作中 / 🔵 已完成 / 🟢 空闲 来标记每个 agent 的状态。你可以像用 tmux 一样分屏、标签页、工作区，也支持鼠标拖拽操作。

herdr 最打动我的一点是**会话持久化**——关掉终端、合上笔记本，agent 不会死。后台 server 一直跑着，你可以随时从另一个终端（甚至手机上通过 ssh）重新接回去，所有 agent 的状态都还在。对于那种需要跑很久的任务（比如大规模重构），不用提心吊胆怕终端突然断了。

和其他 agent 管理工具不太一样的是，herdr 不是一个 GUI app——它是单个 Rust 二进制（大概 10MB），没有 Electron 外壳，不限制操作系统，不需要注册账号，没有遥测。跑在你的终端里，跟你用 tmux 的方式一样自然。

## x eget：安装开源 AI 工具

你大概注意到了，三个工具的安装命令长得一模一样——都是 `x eget use` 接仓库名。

[x eget](https://x-cmd.com) 做的事情不复杂：从 GitHub / GitLab / Codeberg 的官方 Release 页面下载作者发布的预编译二进制，解压放到 `~/.local/bin` 下。它解决了一个实际的问题：**很多刚火起来的新工具还没来得及进 Homebrew 或者 apt，等包管理器收录可能要几周甚至几个月**。x eget 直接从官方 Release 拿，AI 工具发布当天就让你能用上最新版。

另外我比较看重的一点是国内网络环境下 GitHub 下载经常很慢，`x eget` 在下载卡住的时候会自动切到 x-cmd 的加速托管，不用自己配代理或者镜像。

日常使用就是两件事：

- `x eget use <repo>` —— 安装到 `~/.local/bin`
- `x eget upgrade --all` —— 把所有用 x eget 装的工具一键升级到最新版

最重要的是，x eget 是 x-cmd 工具集里的一个子模块，用纯 shell 实现，免 sudo，零依赖，所以不管是在本机、服务器、容器还是 CI 环境里，都能用起来。

## 总结

上面四个工具就是我目前在用的组合：rtk 省 token、abtop 做监控、herdr 管 agent、x eget 管安装。如果你还没用过，赶紧去试试吧。

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```
