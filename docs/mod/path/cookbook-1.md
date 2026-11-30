---
url: /mod/path/cookbook-1.md
---

<Terminal demo="/cookbook/mod/path.cn.json" size="large" />

# x path - 处理 PATH 变量

## 交互式查看 PATH 引入的目录

执行 `x path` 命令后，**x-cmd** 会提供一个交互式 APP，用户能够以此查看 PATH 引入的目录和更多的详细信息。

```sh
x path
```

![x path](/image/mod/path.1_1.webp)

在交互式 APP 中，左列为 PATH 引入的目录，右列为文件包含的可执行文件。并且，APP 支持进一步查看可执行文件的信息。

::: tip
在选择选项按下回车键后，x-cmd 会提供下一步的操作菜单，比如切换到选择的目录、从 PATH 中移除选择的目录等
:::

## 使用 rm 子命令，移除 PATH 中的目录

`x path` 对 PATH 变量的影响仅限于当前会话环境，它不会影响全局环境的 PATH 变量。

比如移除当前会话环境中 PATH 变量引入的 `/opt/homebrew/bin` 目录。

```sh
x path rm /opt/homebrew/bin
```

## 使用 uniq 子命令，去除 PATH 中重复出现的目录

在 PATH 中存在多个相同的目录时，使用 `x path rm <dir>` 命令会从 PATH 中移除所有的目录。

如果你想去除多余的相同目录，执行 `x path uniq` 命令能快速去重。

```sh
x path uniq
```

::: info
x path uniq 可以快速去除 PATH 中重复出现的目录，保持 PATH 整洁
:::
