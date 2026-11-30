---
url: /start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## 概述

Elvish 是使用 Go 开发的新型 shell，适合希望在命令行中进行复杂数据处理和交互操作的用户。x-cmd 工具集已引入 Elvish 以增强其功能和用户体验。

## 安装 x-cmd

::::ol
:::li 使用 curl
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li 使用 wget
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li 已安装 x-cmd 的激活
如果已安装 x-cmd，但在 Elvish 找不到相关命令：

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info 安装时可能出现的错误
执行安装命令时，可能会看到以下错误：

```sh
sh: Cannot set tty process group (No such process)
```

这是由于使用了 `sh -i` 并通过管道传递命令时，`sh -i` 无法获取控制终端 (tty) 来进行交互。这是 shell 的正常行为，不会影响 x-cmd 的安装和正常运行，可安全忽略。
:::

## `x elv --setup` 对 rc.elv 的改变

当用户使用 `x elv --setup` 时，执行以下操作：

1. 在 `$HOME/.config/elvish/lib` 增加两个模块 [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv) 和 [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv)
2. 在 `$HOME/.config/elvish/rc.elv` 中添加一行，启动时启用上述模块

### 激活代码

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- 代码注入操作由 [elv 模块代码](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57) 执行
- 末尾有标识注释 `# boot up x-cmd in Elvish.`
- 作用：引入增强函数，增加 PATH 路径
- 策略：尽量不删除 rc.elv 中的代码，防止误删用户自定义配置

:::tip 配置建议
如果采用 x-cmd 安装了工具（如 starship, asdf），需要在 `rc.elv` 进行配置，建议将配置代码放置在 x-cmd 激活代码**后面**。
:::

## FAQ

:::details 支持情况 {open}
1. **支持 pixi 的安装及自动激活**

2. **以 @ 开头的 alias 的支持情况**
   - 以 @ 开头的 alias 主要用于 LLM 类模块（如 chat 模块的 @gpt, @gemini, writer 模块的 @zh, @en）
   - 由于 Elvish 不支持 @ 开头的 alias，writer 模块中的 alias 改为 `a:en`, `a:zh` 提供
   - 考虑到已采用 `a:` 方式封装模块，writer 直接激活所有语言 alias（其它 shell 根据系统语言选择启用）
   - 当前还无法通过 `x boot alias disable [chat|writer]` 禁用在 Elvish 启动时引入的 alias

**注意**：上述支持仍处于 Beta 功能阶段。
:::
