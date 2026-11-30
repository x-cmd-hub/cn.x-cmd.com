---
url: /mod/theme/cookbook-1.md
---

<Terminal demo="/cookbook/mod/theme.1.cn.json" size="large" />

# x theme (1) - 美化终端

## 交互式预览终端主题

`x theme` 模块可用于修改命令行提示符的显示样式和 `x-cmd` 交互部件的配色，让你的终端更赏心悦目、更个性化。

只需执行以下命令，即可打开交互式 APP，直观地浏览和预览不同的终端主题：

```sh
x theme
```

![x theme](/image/mod/theme.1_1.webp)

- 在交互式 APP 中，你可以方便地选择和调整主题：
    - **上半部分**显示主题列表：
        - **最左侧**是主题类别，如 `cvus`、`scv` 等；
        - **中间部分**代表不同的组件搭配方案，如 `el` 适用于简洁风格，`dracula` 适用于暗黑风格；
        - **最右侧**是配色方案，例如 `blue-1`、`orange-2` 等。
    - **下半部分**显示当前选中主题的实时预览效果，让你在应用前先行体验。

## 查看当前正在使用的主题

主题的命名规则遵循 `<组件搭配方案/配色方案>` 的格式，如 `el/1`、`el/blue-2`。

`el` 表示组件搭配方案，`blue` 表示以蓝色为主调色，`1` 表示颜色偏明亮，`2` 表示颜色偏暗淡。

```sh
x theme current
```

![x theme current](/image/mod/theme.1_2.webp)

## 设置主题

`x theme` 模块内置了 `120+` 种主题，你可以使用 `x theme ls -a` 命令快速查看所有可用主题。

如果想要更改终端主题，可以使用 `x theme use` 命令，在全局环境中应用新的主题：

::::ul
::: li 应用主题 `el`

```sh
x theme use el
```

:::
::: li 应用主题 `dracula/orange-1`

```sh
x theme use dracula/orange-1
```

:::
::: li 随机主题模式

```sh
x theme use random
```

:::
::::

![x theme use random](/image/mod/theme.1_3.webp)

::: tip
上述的 `random` 是一个随机主题模式，每次打开新的 shell 会话时都会自动抽取一个不同的主题，让终端界面保持新鲜感。（算是一个彩蛋主题~）
:::

---
[更多] 如果想进一步了解 theme 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/theme
