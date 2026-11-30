---
url: /mod/gitconfig.md
---
# x gitconfig

Git config 管理
## 介绍



使用 yml 声明式配置文件管理项目 git config，开箱即用管理项目 `.git/config` 的解决方案。



## 使用方式


1. 在项目根路径创建声明式配置文件 `.x-cmd/git/config.yml`
2. 编写 git 配置，我们提供两种配置编写，以下是示例代码
```yml
# 1. 使用 `.` 进行连接关系
core.editor: vim
# 2. 使用对象嵌套
core:
  editor: vim
```
3. 运行命令进行变更应用 `x gitconfig apply`



## 结合 theme 模块提供变更提示



[theme](/mod/theme.md) 模块会在项目目录中进行配置文件的改动时间比较，从而在命令行提示符 (prompt) 中插入变更提示，以提示用户需要进行 `apply` 应用配置。


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## `clone` 仓库后进行配置



在使用 `x git clone`, `x gh cl`, `x gt cl` 等 x-cmd git 系列 CLI 进行项目克隆后，会触发一次 `apply` 应用配置。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gitconfig apply](/mod/gitconfig/apply.md) | 应用 git 配置 yml |
