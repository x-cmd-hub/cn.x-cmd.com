---
url: /mod/githook.md
---
# x githook

Git Hooks 管理
## 介绍



使用 yml 声明式配置文件管理项目 Git Hooks。



Git Hooks：是指可定义在运行 git 操作时所触发的自定义脚本，例如在提交前运行脚本对代码风格，数据格式类型等进行检查。



我们在开发 [gitconfig](/mod/gitconfig.md) 模块中，注意到在不同语言领域中管理 Git Hooks 的方式都不一样，例如 Node 的 husky，Python 的 pre-commit 等，而这些工具的都对语言运行时有所依赖且配置方式以及使用方式都有所不同。



在这个背景下，我们将 Git Hooks 的管理从 gitconfig 模块中抽取出来，创建了 githook 模块。该模块旨在提供一种更通用且便捷的方式来管理 Git Hooks，无需额外下载依赖包，开箱即用的 Git Hooks 管理工具。



## 使用方式


1. 在项目根路径创建声明式配置文件 `.x-cmd/git/hook.yml`
2. 编写 Git Hooks 命令于配置之中
```yml
pre-commit: echo "pre-commit"
post-commit: |
  echo "post-commit-1"
  echo "post-commit-2"
```
3. 运行命令进行变更应用 `x githook apply`



## 自动 `apply` 配置



项目中如果运行了第一次 `x githook apply` 或 `x gitconfig apply` 命令进行配置应用后。此后如果对 hook 配置进行了变更，在触发 hook 前会对配置文件的改动时间进行比较，进而更新 hook 配置改动。



:::info

出于对 hook 的启动和运行效率的考虑，hook 触发环境中是不会加载 x-cmd。



如果想要在 hook 环境中使用 `x`， 可以使用以下的加载方式
```yml
pre-commit: |
  . "$HOME/.x-cmd.root/X"
  x cowsay "pre-commit"
```

:::



## `clone` 仓库后进行配置



在使用 `x git clone`, `x gh cl`, `x gt cl` 等 x-cmd git 系列 CLI 进行项目克隆后，会触发一次 `apply` 应用配置。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x githook apply](/mod/githook/apply.md) | 根据 githook yml 配置文件，在当前的 .git 目录下生成 githook 执行文件，并在当前 git 仓库中激活 |
| [x githook clear](/mod/githook/clear.md) | 清除 hooks 文件并取消配置 |
