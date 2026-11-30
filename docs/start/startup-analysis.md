---
url: /start/startup-analysis.md
---

# 启动分析

## 加载流程

x-cmd 安装在 `$HOME/.x-cmd.root/` 目录。

::::ol
:::li Shell 配置文件加载
交互式 bash 加载 `$HOME/.bash_profile` 或 `$HOME/.bashrc`，包含：
```bash
[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X" # boot up x-cmd.
```
:::

:::li X 启动文件
`$HOME/.x-cmd.root/X` 设置版本并定位代码目录：
- 设置默认版本 `___X_CMD_VERSION_DEFAULT=latest`
- 根据版本设置 `___X_CMD_ROOT` 指向具体安装目录
:::

:::li 版本目录结构
- latest、alpha、beta、v1 等指向八位十六进制版本号目录
- 源码文件夹中的 X 文件加载 xrc 模块
- 十六进制版本号由核心代码生成，精确描述版本
:::
::::

## xrc 模块

xrc 模块负责实际功能加载：

::::ul
:::li 基础加载
加载必要的函数和代码
:::

:::li 配置加载
加载用户的配置文件
:::

:::li 交互环境初始化
- 加载命令补全功能
- 配置 alias
- 加载并配置主题模块
:::
::::
