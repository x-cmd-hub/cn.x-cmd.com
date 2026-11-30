---
url: /mod/starship/cookbook-1.md
---

# x starship - 美化终端

## 交互式预览终端主题

`x starship` 为 [starship](https://starship.rs) 设计的增强模块。只需执行以下命令，即可打开交互式 APP 来预览多款终端主题。

```sh
x starship
```

![x starship](/image/mod/starship.1_1.webp)

::: tip
在交互式 APP 中，左边是主题名称，右边是主题效果样式。用户选择回车后，即可选择使用指定的终端主题
:::

## 查看当前正在使用的主题

以下命令可以查看当前正在使用的终端主题
```sh
x starship current
```

![x starship current](/image/mod/starship.1_2.webp)

## 设置主题

`x starship` 模块内置多种终端主题，你可以使用 `x starship ls` 命令查看所有可用的主题。

如果想要更改终端主题，可以使用 `x starship use` 命令，在全局环境中应用新的主题：

```sh
x starship use gruvbox-rainbow
x starship use pastel-powerline
```

## 不同环境使用不同主题

`x starship` 支持指定不同终端环境使用不同的主题，方便用户区分不同环境。

```sh
# 设置在 VSCode 终端环境使用 jetpack 主题
x starship use --vscode jetpack

# 设置在 Windows Terminal 环境使用 pastel-powerline 主题
x starship use --windows pastel-powerline
```

还可设置在不同 Shell 环境使用不同的主题。
```sh
# 设置在 PowerShell 环境使用 'pastel-powerline' 主题
x starship use --shell powershell pastel-powerline

# 设置在 Fish Shell 环境使用 'jetpack' 主题
x starship use --shell fish jetpack
```

## 自定义终端主题

`x starship` 模块支持用户自定义终端主题，用户可以创建自己的终端主题，并使用 `x starship use` 命令来应用自定义的主题。

```sh
x starship use /path/to/my-theme.json
```

::: info
x starship 支持 JSON 格式的自定义主题文件
:::

---
[更多] 如果想进一步了解 starship 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/starship
