---
url: /mod/env.md
---
# x env

管理和配置用户环境中的软件包、编程语言运行时及命令行工具，支持多版本切换、临时使用、环境变量注入及垃圾回收等功能


::: tip
输入 `x env` 命令来使用 env 模块的交互式 app
:::


## 例子

使用交互式 app 查看和下载软件

```sh
x env
```

列出 node 的所有可用版本

```sh
x env ls -a node
```

在当前 shell 的会话中使用默认版本的 node

```sh
x env try node
```

在当前用户环境中使用使用默认版本的 node

```sh
x env use node
```

使用交互式 app 删除已安装软件

```sh
x env gc
```

使用 v18.12.0 版的 node 运行 helloworld.js 文件

```sh
x env exec node=v18.12.0 -- node helloworld.js
```
## 介绍



env 模块是建立在 pkg 模块( X 的包管理模块)的基础上，是一个管理开发环境和依赖项的工具，用来全局管理所有通过 x 下载的所有软件、插件和语言的版本和环境。

我们注意到当前主流的环境管理工具大部分都是针对某种特定语言，如 node 的 nvm 、 Ruby 的 rvm 、Python 的 pyenv 等

不同的语言需要安装不同的工具，这增加了许多繁琐的操作和学习成本。

在此背景下，我们制作了自己的环境管理模块，通过使用 env ，可以同时管理多个不同的语言和软件。允许开发人员在不同项目之间轻松切换环境配置，确保项目之间的隔离性，以及方便地共享项目的依赖项。

在实现 env 模块过程中，我们除了参考了当前主流的环境管理工具，我们还把重点放在如何实现非全局的情况下，快速使用和切换不同的版本， 并结合 advise 模块和 tui 模块做到更好的使用体验。



## 全局环境与非全局环境的实现方式



全局环境： 我们采用了软连接的方式，在当前及以后新打开的环境中都使用这个环境, 您可以通过` x env use {candidate}` 或 `x env use {candidate}={version} ` 来使用。

非全局环境：


1. 第一种非全局环境，我们用了添加环境变量的方式，只在当前会话中起效, 您可以通过` x env try {candidate} ` 或 ` x env try {candidate}={version} ` 来使用。
2. 第二种非全局模式是针对某个项目或文件，只有在执行这个项目和文件时才使用特定的环境，采用了记录和复原的方式，您可以通过` x env exec {candidate}={version} -- {command} ` 来使用。
3. 另外我们还提供了一种把环境变量注入到函数的非全局使用的方式，您可以通过 ` x {candidate} ` 来使用。



## 其它类似的作品（分三大类）


- 不需要特权，在用户目录下安装
  - 例子:
    1. x-cmd 中的 pkg/env
    2. [asdf](https://github.com/asdf-vm/asdf)
    3. [scoop](https://github.com/ScoopInstaller/Scoop)
  - 优势:
    1. 不需要 root 或者 特权模块，这极大改善了 系统安全性
    2. 因为只对当前用户，甚至可以只对当前 shell session 生效，因此，提高了系统的稳定性
    3. 多个版本并存和多软件组合
  - 劣势:
    1. 如果有多个用户，同一软件 会需要在 多个用户分别安装，占用存储较多:
        - pkg/env 后面可以提供额外的流程，在保证安全的前提下，实现一定程度的共享
    2. 由于不依赖系统库和特定系统，部份软件 **可能** 在性能或者使用体验有一定的损失。
    3. 编译时用的是相对路径依赖 -- 在大部份传统动态依赖库的软件的编译上要做一些调整才能适配，这可能带来一些未知 bug
  - 与 scoop 和 asfd 优势互补:
    - 在调研 asdf 和 scoop，后，发现这两者与我们的需求有一定的差异性
    - asdf的优势:
      - 能够兼容识别 `.nvm` `.pyenv` 等配置文件 -- x-cmd 的pkg/env 不打算兼容:
        - 工作量有点大
        - 我认为 所有的 配置文件应该收起来，放在一个文件夹上，x-cmd 提供的文件夹是 .x-cmd
        - 但我们也尊重用户已有项目的配置。这个时候，提供 asdf 模块 是我们能为用户提供的最好方案。
      - 有一个生气勃勃的社区，而且开放式提交:
        - 对于 软件的来源安全 问题，x-cmd 觉得有必要存在一个 严谨安全的方案，而这可以是 x-cmd pkg/env 的价值
        - 当前 x-cmd pkg/env 是自行编译，或者从来源清楚的软件官网下载，再重新打包
        - 相比数目，x-cmd 更希望先引入最为常用、用于开发、运维、测试的软件，并提供安全可靠的版本
        - 因此，我们暂时不会提供开放式提交方式。同时 我们非常乐见 asdf 的成功，同时对做一件同质化事情毫无兴趣。
        - 现在的策略是，从 asdf 中挑选持续维护且用户量较大的 pkg，陆续添加到 pkg/env 内。
    - scoop 的优势:
      - 提供了众多适用于 windows 的桌面软件: x-cmd pkg/env提供的大多是跨系统使用的软件，并优先 linux 系的软件
      - 有一个生气勃勃的社区，而且开放式提交:
        - 我们乐见 scoop 社区的成长和成功；不打算重复这方面的 努力
        - 作为我们的支持，x-cmd 引入了 scoop 模块，看后面如何协助提升用户体验。
    - x-cmd pkg/env 相较之下的优势:
      - 能够在 ash 和 dash 使用，因此也能在 alpine 使用
      - 对中国网络下载进行了优化
      - 其它与 x-cmd 模块结合的特别优势 （ 某种意义上，pkg 首先是为了 这些 模块及其后面的需求 而生 ）
  - 因此我们引入了这两个模块，借助这两个模块，用户可以快速安装，快速使用 asdf 和 scoop，我们也加入了 命令补全。
    1. asdf，点击可查看我们在 asdf 模块上的努力
    2. scoop: 值得一提的是，scoop 采用 powershell 来编写，用户可以通过 scoop 模块，在 WSL 或者 gitbash 直接调用 scoop 来安装 windows 类软件
- 管理器本身安装需要特权，但 安装软件时不需要的:
  1. chocolatey
     - 我们提供了 choco 模块 -- 这是我用的第一个 windows 包管理器（2016年），以此致敬。
  2. nix, guix, brew:
     - nix 和 guix 和 brew 都是 非常成功 和 有影响力的方案，x-cmd 会不断学习
     - 通过 [proxy 模块](/mod/proxy.md)加强中国区的用户体验
     - 通过 [install 模块](/install/.md)，可以实现统一常用包的名称，减轻跨系统开发者的困扰
- 系统自带包管理器(安装需要特权):
  - apk, apt, dnf, yum
  - pacman, msys2
  - port/macport
  - apk
  - 这些方案我们都有计划研究，正如上所述，我们会在 [proxy 模块](/mod/proxy.md) 和 [install 模块](/install/.md) 协助用户更好地使用。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x env try](/mod/env/try.md) | 在当前 shell 会话中临时使用指定包。底层调用 `x pkg try`。 |
| [x env untry](/mod/env/untry.md) | 从当前 shell 会话中移除指定包。底层调用 `x pkg untry`。 |
| [x env use](/mod/env/use.md) | 将指定包添加到用户环境。底层调用 `x pkg use`。 |
| [x env unuse](/mod/env/unuse.md) | 从用户环境中移除指定包。底层调用 `x pkg unuse`。 |
| [x env upgrade](/mod/env/upgrade.md) | 升级用户环境中的指定包到 'default' 版本。底层调用 `x pkg upgrade`。 |
| [x env boot](/mod/env/boot.md) | 为指定 pkg 应用注入相应环境变量。例如 java 的 JAVA_HOME |
| [x env unboot](/mod/env/unboot.md) | 清除 `env boot` 命令注入的环境变量 |
| [x env gc](/mod/env/gc.md) | 在不影响正在使用的 pkg 或者其依赖的前提下, 卸载pkg(如果在参数中指定), 同时尽力而为地移除未被任何软件包引用的孤立软件包以释放磁盘空间。 |
| [x env --app](/mod/env/--app.md) | 使用交互式 app 查看和安装软件 |
| [x env ls](/mod/env/ls.md) | 列出正在使用或可用的候选版本 |
| [x env ll](/mod/env/ll.md) | 显示所有软件和语言及其分类 |
| [x env la](/mod/env/la.md) | 列出指定 package 的所有可用版本 |
| [x env depend](/mod/env/depend.md) | 查看 package 的依赖关系 |
| [x env which](/mod/env/which.md) | 显示已安装命令的路径 |
| [x env exec](/mod/env/exec.md) | 使用指定 pkg 应用运行可执行文件 |
| [x env var](/mod/env/var.md) | 备份或恢复环境 |
