---
url: /mod/env/cookbook-1.md
---

# x env (1) - 交互式搜索和安装软件工具

## 交互式搜索和安装软件工具

`x env` 模块是基于 `x-cmd pkg` 体系构建的开发环境和依赖项管理工具，能用于安装和管理 `500+` 个软件工具，且不需要 `root` 权限。

执行以下命令，即可打开交互式 APP，轻松地搜索、安装所需的工具和依赖。

```sh
x env
```

<!-- [image] 展示 x env 的交互式 APP -->
![x env --app 1](/image/mod/env.1_1.webp)
<!-- [image] 展示 x env 的下一步快捷操作菜单 -->
![x env --app 2](/image/mod/env.1_2.webp)

- 在交互式 APP 中：
    - **左侧列**：显示软件工具的分类和软件包名，如 `lang/python`、`lang-js-ts/node`、`data-line/fzf` 等。
    - **中间列**：展示所选软件工具的可选版本，帮助用户选择合适的版本进行安装。
    - **右侧列**：提供软件的相关信息，包括软件的简要介绍、官网链接，开源协议等，以帮助用户快速了解软件详情。
    - 在选择软件按下回车键后，将提供下一步快捷操作菜单，如安装并使用软件等。


## 安装并使用指定软件工具

使用 `x env use` 命令，可以将软件安装到全局环境。无论是重启终端，还是开启新会话，该软件都会处于激活状态，方便随时使用。

如果你需要使用指定版本的软件，可以在命令中指定版本号。以安装和使用 `python` 为例：

```sh
x env use python
x env use python=v3.11.0+23.11.0-1
```

<!-- [image] 展示 x env use python 安装 python 的流程 -->
![x env use](/image/mod/env.1_3.webp)

## 从全局环境中移除指定软件工具

如果您想从全局环境中取消某个软件的使用，可以使用 `x env unuse` 命令。如从全局环境中移除 `python`：

```sh
x env unuse python
```

<!-- [image] 展示 x env unuse python 命令的输出 -->
![x env unuse](/image/mod/env.1_4.webp)

## 仅在当前环境中安装并使用指定软件工具

有时你可能想尝试新的软件或新版本，但不希望它们影响全局环境配置。

例如，试用 `fzf` 和 `v23.9.0` 版本的 `node`：

```sh
x env try fzf node=v23.9.0
```

<!-- [image] 展示 x env try 命令安装和使用软件的流程 -->
![x env try](/image/mod/env.1_5.webp)

通过上述方式安装的软件或版本只会在当前会话中有效，关闭终端或退出当前会话后，它们会被自动清除，非常适合开发测试或临时任务。

---
[更多] 如果想进一步了解 env 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/env
