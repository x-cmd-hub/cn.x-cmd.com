---
url: /mod/apt/cookbook-1.md
---

# x apt - 告别繁琐，拥抱更智能的 Debian/Ubuntu 包管理

对于经常在 Debian、Ubuntu 或其衍生系统（如 Kali、Raspberry Pi OS）上工作的你来说，`apt` 命令一定不陌生。但你是否曾觉得原生 `apt` 在搜索软件包、切换国内镜像源或检查安全漏洞时略显不便？`x apt` 就是为了解决这些痛点而生的！它不仅包含了 `apt` 的所有功能，更在此基础上提供了诸多增强特性，让你的包管理工作流更加高效和愉悦。

<Terminal demo="/cookbook/mod/apt.1.cn.json" size="large" />

## 亮点速览

::::ul
:::li 交互式探索
告别 `apt search` 的信息洪流，使用 `fzf` 或 `pick` 驱动的交互界面轻松查找、预览和选择软件包。
:::

:::li 一键换源
内置国内常用镜像源（阿里、清华、中科大等），`x apt mirror` 让你轻松切换，告别手动修改 `sources.list` 的繁琐。
:::

:::li 安全扫描
集成 `osv-scanner`，`x apt osv` 助你一键扫描已安装软件包的已知漏洞，守护系统安全。
:::

:::li 智能代理
`x apt proxy` 让你更方便地为 `apt` 操作配置和管理网络代理。
:::

:::li 无缝 sudo
对于需要 root 权限的操作（如安装、更新、换源），`x apt` 会智能地使用 `sudo` 执行，无需你手动添加。
:::
::::

## 交互式探索：像逛应用商店一样查找软件

厌倦了 `apt search` 后滚屏查找？直接运行 `x apt` (或 `x apt fz`) 试试！

```sh
x apt
```

这会启动一个基于 `fzf` 的交互式界面（如果你的环境支持）。你可以：

1.  **实时搜索:** 输入关键词，列表会动态过滤软件包。
2.  **详细预览:** 选中一个软件包，右侧窗口会显示 `apt show` 的信息，包括描述、版本、依赖等，并带有语法高亮，阅读更舒适。
3.  **快捷操作:** 选择软件包后，会弹出菜单让你选择下一步操作：安装、重装、查看详情、甚至浏览该软件包的官方仓库页面！

![x apt](/image/mod/apt.1_1.webp)

这种交互方式极大地提高了查找和决策安装软件的效率。

## 告别手动换源：轻松切换国内镜像

在国内网络环境下，官方的 `apt` 源速度可能不理想。`x apt mirror` 让切换镜像源变得前所未有的简单。

首先，查看当前支持哪些镜像源：

```sh
x apt mirror ls
```

你会看到类似这样的列表，包含了常用的国内镜像站点及其简称：

```
Code          Url                                  Name
ali           mirrors.aliyun.com                   阿里云镜像
tuna          mirrors.tuna.tsinghua.edu.cn         清华大学镜像
bfsu          mirrors.bfsu.edu.cn                  北京外国语大学镜像
ustc          mirrors.ustc.edu.cn                  中国科学技术大学镜像
tencent       mirrors.tencent.com                   腾讯云镜像
```

想要切换到清华大学的镜像源？只需执行：

```sh
x apt mirror set tuna
```

`x apt` 会自动备份你当前的源配置，然后根据你的系统（Ubuntu/Debian/Kali/Raspberry Pi）和架构，智能地修改 `/etc/apt/sources.list` 或相关文件，将官方源替换为清华源（安全更新源通常会保留官方或特定镜像）。最后，它会自动运行 `apt update` 来刷新软件包列表。整个过程无需手动编辑文件，一步到位！如果想恢复到之前的配置，可以使用 `x apt mirror unset`。

## 系统安全扫描：防患于未然

你的系统是否安装了存在已知漏洞的软件包？`x apt osv` 可以帮你检查。

```sh
x apt osv
```

这个命令会调用强大的 `osv-scanner` 工具，扫描你系统上通过 `dpkg` 安装的所有软件包（也就是 `apt` 管理的包），并与 OSV (Open Source Vulnerability) 数据库进行比对，列出存在的安全漏洞。这对于维护服务器或开发环境的安全至关重要。

::: tip
`x apt` 通过这些精心设计的增强功能，极大地提升了原生 `apt` 的使用体验。它不仅保留了 `apt` 的全部能力（你可以像以前一样使用 `x apt update`, `x apt upgrade`, `x apt remove <package>` 等命令），还通过交互式界面、便捷的镜像和代理管理、以及安全扫描等特性，让你在 Debian/Ubuntu 系的包管理工作中更加得心应手。
:::

现在就试试 `x apt`，感受更智能、更高效的命令行包管理吧！
