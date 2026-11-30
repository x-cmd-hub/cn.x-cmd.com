---
url: /start/shell.md
---

# X-CMD 在 POSIX 与非 POSIX Shell 上的运行模式

🎯 本文档介绍 x-cmd 在 `dash`、`bash`、`zsh`、`fish`、`nushell`、`elvish` 等 Shell 上的运行模式。

## POSIX Shell

x-cmd 采用 `POSIX` 兼容的 Shell 语法，以最轻量/高效的方式在大多数系统上运行。

:::tip 关于 POSIX 标准的说明
本文采用 Posix Shell 和 Non-Posix Shell 两种方式来区分，是让用户更容易理解的阐述方式，不讨论 Posix Shell 的标准性。
:::

在开发过程中，x-cmd 旨在利用主流 `POSIX Shell` 实现的共性。例如，`local` 关键字虽未列入 POSIX 标准规范，但除了 `KSH AJM 93` (ksh 的变种) 之外，大多数 POSIX Shell 都支持。因此，为了提升工程化能力和运行效率，x-cmd 选择了广泛使用 local，并放弃了在 KSH AJM 93 以库方式运行的可能性。

## 两种运行方式

::::ul
:::li 库函数模式
直接在 Shell 上以函数方式运行 x-cmd。

**优势：**
- **低启动开销**：x-cmd 的代码直接在当前 Shell 进程中执行，无需额外启动新进程
- **状态共享便捷**：x-cmd 的应用模块所做的改动可以通过 Shell 变量直接传递，无需进程间通讯
:::

:::li 外部命令模式
在 Shell 上启动 `POSIX Shell` 作为运行时使用 x-cmd。

对于 `非 POSIX Shell`，由于不能直接运行 x-cmd 的代码，需要借助系统 shell 以外部命令方式调用。

**实际体验：**
- 系统 shell (/bin/sh) 启动速度和运行速度都很快，x-cmd 严格按照惰性加载组织，延迟很低
- x-cmd 的应用场景绝大多数是 TUI 应用（如 `x ollama`, `x gh`, `x ls`），外部命令模式一样可以充分展现能力
- 与网络延迟相比，进程启用开销微乎其微
:::
::::

## POSIX Shell -- 默认采用库函数模式

在 bash, dash, ash, zsh 中，x-cmd 默认以 **库函数模式** 运行。

::::ul
:::li Bash
`Bash` 是最常见的 `POSIX Shell`，广泛应用于 Linux 及类 Unix 环境。

**Bash 4/5**
- 主流 Linux 发行版及 WSL 均默认提供 Bash 4 或 Bash 5
- `Git for Windows` 自 2023 年起默认使用 Bash 5
- `cosmo` 生态中的 Bash 也是 Bash 5

**Bash 3**
- MacOS 默认的 `/bin/sh` 仍基于 Bash 3，由于 GPLv3 许可证限制，短期内不太可能升级
- x-cmd 在代码上已作了相应的规避和适配
:::

:::li Zsh
MacOS 与 Kali Linux 都预装 `zsh` 并设为默认 Login Shell，具备强大的交互能力和丰富的扩展特性。

zsh 的行为与 bash, ash, dash 有不少区别，x-cmd 也一直审时度势，扬长避短。
:::

:::li Dash
Debian 及其衍生发行版（Ubuntu、Kali、Manjaro 等）默认将 `dash` 作为 `/bin/sh`。dash 是轻量级 Shell 的典型代表，运行速度极快，但缺少部分高级特性。
:::

:::li Ash
`BusyBox` 和 `Alpine` 默认使用的 Shell，在 Docker 及轻量级 Linux 发行版中被广泛使用，是最小化 Linux 系统的首选 Shell。
:::
::::

## 非 POSIX Shell -- 默认采用外部命令模式

x-cmd 以**外部命令模式**支持以下 Shell，并根据各自的设计特点做了相应调整：

::::ul
:::li [nushell](/start/nushell.md)
采用数据驱动的管道设计，其数据处理模式非常优秀，与 x-cmd 的数据流理念高度契合。
:::
:::li [elvish](/start/elvish.md)
拥有 `Lisp` 风格的函数式 Shell，独特且创新。
:::
:::li [xonsh](/start/xonsh.md)
结合 Python 语法的 Shell，既具备 Shell 特性，又能直接运行 Python 代码。
:::
:::li [fish](/start/fish.md)
设计取舍相当优秀，默认提供丰富的补全和高效交互体验。
:::
:::li [tcsh](/start/tcsh.md)
FreeBSD 默认的 Login Shell，以 Word 为基础的数据流处理方式独具特色。
:::
:::li [powershell](/start/powershell.md)
Windows 预装的 Shell，支持对象管道传递。了解更多 [模块](/mod/.md)
:::
::::

## FAQ

:::details Ksh 的支持情况 {open}
x-cmd 目前对 Ksh（KornShell），特别是 PD Ksh（OpenBSD 默认 Shell）的支持有限。

- 由于 Ksh 93 不支持 `local` 关键字，其兼容性问题对代码影响较大，短期内不作为支持重点
- KSH AJM 93u 由于函数变量作用域的问题，x-cmd 不太可能以函数模式进行支持，但会以外部命令模式兼容
- 尚未在 OpenBSD 进行过全面测试，也未移植 PKG 系统至 OpenBSD 和 FreeBSD，因此 PD Ksh 适配暂不优先处理

如有需求，可[提交 Issue 或邮件反馈](/start/community.md)。
:::
