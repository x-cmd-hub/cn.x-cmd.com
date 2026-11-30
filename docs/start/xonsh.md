---
url: /start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## 概述

xonsh 是由 Python 驱动的 shell，支持在命令行中混合使用 Python 和 shell 命令。x-cmd 工具集已引入 xonsh 以增强其功能和用户体验。

## 安装 x-cmd

::::ol
:::li 使用 curl
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li 使用 wget
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li 已安装 x-cmd 的激活
如果已安装 x-cmd，但在 xonsh 找不到相关命令：

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## `x onsh --setup` 对 .xonshrc 的改变

当用户使用 `x onsh --setup` 时，在 `$HOME/.xonshrc` 中添加一行启动代码，以在启动 xonsh 时启用 [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) 模块。

### 激活代码

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- 末尾有标识注释 `# boot up x-cmd.`
- 作用：引入增强函数，增加 PATH 路径
- 策略：尽量不删除 .xonshrc 中的代码，防止用户自定义配置丢失

:::tip 配置建议
如果采用 x-cmd 安装了工具（如 starship, asdf），需要在 .xonshrc 进行激活或配置，建议在 x-cmd 激活代码**后面**添加配置代码。
:::

## FAQ

:::details 支持情况 {open}
**支持的系统/环境：** Linux、MacOS、WSL、Cygwin、MSYS2（如 Gitbash）

**x-cmd 提供的工具：**
- [常用命令封装](/mod/zuz.md)：cd、ip、ps、tar、apt、brew 等，比原生命令更智能
- [轻量包管理工具](/pkg/.md)：使用 shell 和 awk 实现，可快速获取常用软件
- [实用网站 CLI](/mod/cht.md)：github.com、cht.sh 等 API 封装
- [AI 工具](/mod/openai.md)：ChatGpt/Gemini/Jina.ai 等的 CLI

**注意**：上述支持仍处于 Beta 功能阶段。
:::

:::details 当前问题 {open}
1. **@命令调用问题**

   在 xonsh 里，`@<name>` 会被解释为 annotation。不提供参数时（如 `@gemini`），xonsh 会等待用户传入被装饰的函数。可输入 `;` 来避免，如 `@gemini ;`。

2. **pipe 问题**

   尝试对 x 命令进行函数包装以获取 xonsh 环境变量时，在 pipe 的处理和判断方面会出现难以处理的问题。因此当前的 x 命令将关闭环境变量，转而采用通过文件传递，以保证 pipe 可以正常使用。
:::
