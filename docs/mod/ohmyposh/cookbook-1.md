---
url: /mod/ohmyposh/cookbook-1.md
---

# x ohmyposh - 美化终端

## 交互式预览终端主题

`x ohmyposh` 为 [oh-my-posh](https://ohmyposh.dev) 设计的增强模块。只需执行以下命令，即可打开交互式 APP 来预览多款终端主题。

```sh
x ohmyposh
```

![x ohmyposh](/image/mod/ohmyposh.1_1.webp)

::: tip
在交互式 APP 中，左边是主题名称，右边是主题效果样式。用户选择回车后，即可选择使用指定的终端主题
:::

## 查看当前正在使用的主题

以下命令可以查看当前正在使用的终端主题
```sh
x ohmyposh current
```

![x ohmyposh current](/image/mod/ohmyposh.1_2.webp)

## 设置主题

`x ohmyposh` 模块内置了 `120+` 种终端主题，你可以使用 `x ohmyposh ls` 命令查看所有可用的主题。

如果想要更改终端主题，可以使用 `x ohmyposh use` 命令，在全局环境中应用新的主题：

```sh
x ohmyposh use montys
x ohmyposh use half-life
```

## 不同环境使用不同主题

`x ohmyposh` 支持指定不同终端环境使用不同的主题，方便用户区分不同环境。

```sh
# 设置在 VSCode 终端环境使用 half-life 主题
x ohmyposh use --vscode half-life

# 设置在 Windows Terminal 环境使用 blueish 主题
x ohmyposh use --windows blueish
```

还可设置在不同 Shell 环境使用不同的主题。
```sh
# 设置在 PowerShell 环境使用 'montys' 主题
x ohmyposh use --shell powershell montys

# 设置在 Fish Shell 环境使用 'half-life' 主题
x ohmyposh use --shell fish half-life
```

## 自定义终端主题

`x ohmyposh` 模块支持用户自定义终端主题，用户可以创建自己的终端主题，并使用 `x ohmyposh use` 命令来应用自定义的主题。

```sh
x ohmyposh use /path/to/my-theme.json
```

::: info
x ohmyposh 支持 JSON 格式的自定义主题文件
:::

---
[更多] 如果想进一步了解 ohmyposh 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/ohmyposh
