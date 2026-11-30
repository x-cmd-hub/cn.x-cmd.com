---
url: /mod/brew/cookbook-1.md
---

<Terminal demo="/cookbook/mod/brew.1.cn.json" size="large" />

# x brew (1) - 交互式 UI 与镜像源管理

## 交互式搜索软件工具

执行 `x brew` 命令后，**x-cmd** 会提供一个 `fzf` 交互式 APP，用户能够以此搜索各种软件工具和软件的安装信息。

```sh
x brew
```

![x brew](/image/mod/brew.1_1.webp)

在交互式 APP 中，左侧一列是软件工具的包名，右侧窗口显示软件工具的安装信息，如版本、依赖项。

## 更改 Homebrew 的镜像源

`x brew` 使用 `$HOMEBREW_PREFIX/etc/homebrew/brew.env` 文件配置 `Homebrew` 的下载源。

使用以下命令即可设置 `Homebrew` 的下载源为清华大学镜像源。

```sh
x brew mirror set tuna
```

此外，`x brew` 还支持设置阿里云、中国科学技术大学等镜像源，你可以运行 `x brew mirror ls` 命令查看。

## 常用命令

::::ul
:::li 安装软件包
```sh
x brew install node
```
:::

:::li 搜索软件包
```sh
x brew search python
```
:::

:::li 列出已安装
```sh
x brew list
```
:::

:::li 升级所有
```sh
x brew upgrade all
```
:::
::::

::: tip
在 macOS 上使用 Homebrew 遇到下载慢的问题？试试 `x brew mirror set tuna` 切换到清华镜像！
:::

---
[更多] 如果想进一步了解 brew 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/brew
