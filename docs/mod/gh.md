---
url: /mod/gh.md
---
# x gh

在命令行管理 GitHub 工作


::: tip GitHub 私人令牌获取: https://github.com/settings/tokens
- 交互环境中可使用 `x gh init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x gh --cfg token=<token>` 添加私人令牌
:::


## 例子

获取当前用户信息

```sh
x gh user info
```

开启交互式表格查看当前用户仓库

```sh
x gh repo app
```
## 介绍



gh 模块是由 x-cmd 团队基于 GitHub API 使用 Shell 与 AWK 封装 GitHub CLI 模块，旨在以轻便高效的方式管理 GitHub 的工作流程。


- 作为 x-cmd 的模块之一，gh 模块提供开箱即用的完整功能以及友好的命令行补全。
- gh 模块在命令设计遵循 x-cmd CLI 的设计理念，从而保持与其它 x-cmd CLI 的使用一致性。
- 使用 x-cmd 的 TUI 体系，提供一致且易用的命令行交互界面。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo](/mod/gh/repo.md) | 仓库管理 |
| [x gh issue](/mod/gh/issue.md) | 仓库 issue 管理 |
| [x gh pr](/mod/gh/pr.md) | 仓库 pull request 管理 |
| [x gh action](/mod/gh/action.md) | GitHub action 管理 |
| [x gh readme](/mod/gh/readme.md) | 下载 readme 文件 |
| [x gh codeurl](/mod/gh/codeurl.md) | 获取 GitHub 资源地址 |
| [x gh anyrun](/mod/gh/anyrun.md) | 通过 GitHub Actions 远程运行脚本 |
| [x gh package](/mod/gh/package.md) | GitHub packages 管理 |
| [x gh secret](/mod/gh/secret.md) | GitHub secret 管理 |
| [x gh user](/mod/gh/user.md) | 用户管理 |
| [x gh org](/mod/gh/org.md) | 组织管理 |
| [x gh team](/mod/gh/team.md) | 团队管理 |
| [x gh ddgo](/mod/gh/ddgo.md) | DuckDuckGo 搜索 GitHub 相关的信息列表 |
| [x gh ddgoai](/mod/gh/ddgoai.md) | DuckDuckGo 和 AI 模块搜索总结 GitHub 相关的信息列表 |
| [x gh browse](/mod/gh/browse.md) | 使用浏览器打开 GitHub 资源 |
| [x gh avatar](/mod/gh/avatar.md) | 用户地址薄管理 |
| [x gh init](/mod/gh/init.md) | 使用交互模式初始化配置 |
| [x gh wf](/mod/gh/wf.md) | `x gh action workflow` 的简写别名 |
| [x gh run](/mod/gh/run.md) | `x gh action run` 的简写别名 |
| [x gh art](/mod/gh/art.md) | `x gh action artifact` 的简写别名 |
| [x gh notification](/mod/gh/notification.md) | 通知管理 |
| [x gh cl](/mod/gh/cl.md) | `x gh repo clone` 的简写别名 |
| [x gh search](/mod/gh/search.md) | 搜索仓库和主题 |
