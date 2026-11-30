---
url: /mod/asdf.md
---
# x asdf

asdf 是一款可扩展的版本管理器，支持 Ruby、Node.js、Elixir、Erlang 等多种开发语言环境和软件工具的安装。


::: tip
asdf 生态依赖 git 命令，如果你的环境中缺少 git，在使用 asdf 安装部分软件时可能会失败
:::

::: tip asdf 模块现已支持使用 Go 重写的 asdf 版本，即 0.16.0 及以上版本。
相较于此前的 Bash 实现（如 0.15.0 及更早版本），新版本内部结构发生了较大变动，推荐用户阅读官方迁移指南以确保平稳升级：https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## 例子

打开交互式 APP 搜索软件并进行安装

```sh
x asdf
```

在全局环境中安装并使用 nodejs

```sh
x asdf use nodejs
```

卸载安装的 nodejs

```sh
x asdf unuse nodejs
```

取消激活 asdf, 使 asdf 安装的软件不能直接运行

```sh
x asdf --deactivate
```

## 使用

```sh
x asdf [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `asdf` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x asdf --install](/mod/asdf/--install.md) | 安装指定版本的 asdf |
| [x asdf --uninstall](/mod/asdf/--uninstall.md) | 卸载 asdf 并清除相关数据（HOME 目录下的 .asdf 目录） |
| [x asdf --activate](/mod/asdf/--activate.md) | 激活 asdf, 使全局安装的软件可以直接运行 |
| [x asdf --deactivate](/mod/asdf/--deactivate.md) | 取消激活 asdf, 新启动的 shell 将不会自动加载 asdf 的环境变量(例如 PATH); 因此 asdf 全局安装的软件将不能直接运行 |
| [x asdf --upgrade](/mod/asdf/--upgrade.md) | 更新 asdf 到最新版本 |
| [x asdf ls](/mod/asdf/ls.md) | 列出已安装软件 |
| [x asdf lr](/mod/asdf/lr.md) | 列出可安装的软件 |
| [x asdf use](/mod/asdf/use.md) | 下载指定包的 plugin 、安装指定版本，并将其设置为 global 版本。(增强功能，相当于 plugin add + install + set --home) |
| [x asdf unuse](/mod/asdf/unuse.md) | 卸载指定包并移除其 plugin。(相当于 plugin remove ) |
| [x asdf ddgo](/mod/asdf/ddgo.md) | 使用 DuckDuckGo 搜索 asdf github 仓库的软件相关的信息 |
| [x asdf ddgoai](/mod/asdf/ddgoai.md) | 使用 DuckDuckGo 和 AI 模块总结筛选 asdf 软件的相关内容列表 |
| [x asdf --](/mod/asdf/--.md) | 直接运行 asdf 命令 |
