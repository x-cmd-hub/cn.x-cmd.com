---
url: /mod/env/cookbook-2.md
---

# x env (2) - 管理和升级软件工具

## 升级已安装的软件

`x env` 能让你的软件管理更加方便。如果你需要升级已经安装的软件工具，以获得新功能或修复已知问题，可以使用 `x env upgrade` 命令。

例如，升级 `deno` 的版本：

```sh
x env upgrade deno
x env upgrade deno=v2.2.2
```

<!-- [image] x env upgrade 升级软件的输出 -->
![x env upgrade](/image/mod/env.2_1.webp)

## 查看已在全局环境中使用的软件工具

为了方便用户查看 `x env use` 命令安装的软件工具，默认在交互式环境下，`x env ls` 命令会提供交互式 APP。

```sh
x env ls
```

<!-- [image] 展示 x env ls 的交互式 APP -->
![x env ls 1](/image/mod/env.2_2.webp)
<!-- [image] 展示 x env ls 的下一步快捷操作菜单 -->
![x env ls 2](/image/mod/env.2_3.webp)

- 在交互式 APP 中：
    - **实时搜索**：在输入框中键入关键词，您可以快速搜索特定软件工具。
    - **快捷操作菜单**：选择某个软件后，按下回车键将展示一系列操作选项，例如升级、删除软件等。

如果你想以简单的列表形式查看，可以使用以下方式：

```sh
x env ls | cat
```

<!-- [image] 展示 x env ls 的列表形式 -->
![x env ls 3](/image/mod/env.2_4.webp)

这将输出一个按行显示的列表，帮助您快速了解已在全局环境中启用的软件工具。

## 列出已安装的软件工具

如果你想查看所有已安装的软件工具，无论是否在全局环境中启用，可以使用 `-i` 命令选项来列出所有已安装的工具：

```sh
x env ls -i
```

---
[更多] 如果想进一步了解 env 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/env
