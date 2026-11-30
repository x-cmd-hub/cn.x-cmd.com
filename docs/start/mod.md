---
url: /start/mod.md
---

# X-CMD 中的模块

X-CMD 的每项功能以<u>模块为单位</u>进行 shell/awk 代码封装：

- 除核心模块外，其他模块**按需加载**
- 优先使用 POSIX Shell 代码实现，保持轻量级
- 需要性能的功能，使用开源二进制项目的 shell 层封装

通过 `x <模块名>` 直接使用模块，常用模块还提供函数直接调用方式。

::::ul
:::li 压缩与解压：zuz 模块
- `x z` 调用 `x zuz z`，按后缀名压缩文件
- `x uz` 解压任何格式压缩包
- [=> zuz 文档](/mod/zuz.md)
:::

:::li cd 增强：cd 模块
- 类似 autojump 和 z 的增强版 cd
- `cd` 即调用 `x cd`，提供自由的文件夹跳转
- 设置别名：`alias c='x cd'`
- [=> cd 文档](/mod/cd.md)
:::

:::li 主题切换：theme 模块
`x theme` 选择主题，支持 bash/zsh/dash/ash
- [theme 模块文档](/mod/theme.md)
- [theme 上手指南](/theme/.md)
:::

:::li 环境管理：env 模块
nvm + pyenv + sdkman + direnv，功能与 asdf 类似，底层实现不同
- [env 模块文档](/mod/env.md)
:::

:::li 工作区管理：ws 模块
提供工作区<sup>workspace</sup>环境管理，支持定制环境变量和专用脚本模块
- [ws 模块文档](/mod/ws.md)
:::
::::

## 核心模块 env 和 pkg

x-cmd 提供多版本工具链的下载、使用、管理功能：

- **env**：实现环境管理功能
- **pkg**：面向用户的友好封装模块

x-cmd 不是全面的包管理工具，核心目标：

1. 提供开发运行时，支持脚本快速无感部署（不需 sudo，不需人工安装）
2. 提供常用工具，一般不需要 sudo 权限
3. 工具尽可能跨平台，便于编写跨平台脚本

- [env](/mod/env.md) 模块文档
- [pkg 列表](/pkg/.md)

## 软件使用模式

::::ol
:::li 临时使用
`x <软件名称>` 按需下载并直接执行，**非安装模式**
- 软件只能通过 `x <软件名称>` 调用
- 快捷，不污染用户环境
:::

:::li 当前环境安装
`x env try jq` 在当前环境安装 jq
- 可用 `jq` 直接调用
- 修改当前 shell 环境变量，不影响其他 shell
:::

:::li 全局安装
`x env use jq` 全局安装
- 二进制加入 x-cmd 的 bin 目录
- 自动添加到 `$PATH`，所有 shell 可用
:::
::::

::: warning 环境变量例外
少数软件安装后还需额外环境变量，如早期 Java 需 `JAVA_HOME`。

- 仅当前 shell 及新启动 shell 加载环境变量
- 其他 shell 需重启或使用 `x env boot java`
:::

## 更多模块

[=> 模块列表](/mod/.md) 包含常用稳定的模块。未列出的模块也可用，但文档待完善，功能可能调整。

## FAQ

:::details 正在开发的模块何时发布？ {open}

当前开发中的模块约 200 个，因精力有限，仅发布必需模块。
:::

:::details 如何支持 x-cmd 的工作？ {open}

- [x-cmd hub](https://hub.x-cmd.com) / [hub 上手指南](/start/hub.md)
- [x-cmd 赞助商计划](/support.md)
:::
