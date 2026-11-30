---
url: /mod/pixi/cookbook-1.md
---

# x pixi - 轻松驾驭 Pixi，跨平台包管理利器

对于追求高效和跨平台一致性的命令行爱好者来说，`pixi` 是一个基于强大 conda 生态的优秀工具。而 `x pixi` 模块则更进一步，旨在为你提供更流畅、更智能的 `pixi` 使用体验。它不仅能自动处理 `pixi` 的安装和激活，还特别为中国用户优化了下载 pixi 的体验，并引入了如 `la`、`use` 等便捷命令，让包管理和环境配置变得前所未有的简单。

<Terminal demo="/mod/pixi.cn.json" size="large" />

## 首次运行？`x pixi` 为你搞定一切！

忘记繁琐的安装步骤吧！当你第一次运行 `x pixi` 相关命令时，它会自动检测你的环境。如果 `pixi` 尚未安装，`x pixi` 会为你下载、安装并激活它。对于中国大陆的用户，它还会智能地选择速度更快的 Codeberg 镜像源，告别下载等待的烦恼。

::: tip
如果你只是想探索一下 `pixi` 的世界，直接运行 `x pixi` 即可启动交互式界面
:::

如果你只是想探索一下 `pixi` 的世界，直接运行：

```sh
x pixi
```

这会启动一个交互式的界面（基于 `fzf`），让你能够：

1.  **模糊搜索** `pixi` 支持的海量软件包。
2.  **实时预览** 包的详细信息。
3.  **快速选择** 下一步操作，例如查看详情、临时运行、全局安装等。

**(示意图：`x pixi` 启动的 fzf 交互式搜索和预览界面)**

这个交互式浏览器是发现新工具、了解包详情的绝佳入口。

## 软件包管理：`use` 与 `unuse`

`x pixi` 引入了 x-cmd 风格的 `use` 和 `unuse` 命令，让你更直观地管理通过 `pixi` 全局安装的软件包（这些包通常位于 `~/.pixi/bin` 目录下）。

**安装工具：**

想要在你的用户环境中安装 `fish` shell？只需：

```sh
x pixi use fish
```

这等同于运行 `pixi global install fish`。你也可以一次安装多个包：

```sh
x pixi use fish jq  # 同时安装 fish 和 jq
```

**查看已安装工具：**

想看看你全局安装了哪些 `pixi` 包？

```sh
x pixi use ls
```

这会列出所有全局安装的包及其依赖，相当于 `pixi global ls`。

**卸载工具：**

不再需要 `fish` 了？

```sh
x pixi unuse fish
```

或者使用 `use rm` 子命令：

```sh
x pixi use rm fish
```

这两种方式都等同于 `pixi global uninstall fish`，会将其从你的全局环境中移除。

## 环境激活控制：`--activate` 与 `--deactivate`

`x pixi` 在安装后默认会进行"激活"，这意味着它会将 `pixi` 的 `bin` 目录（通常是 `~/.pixi/bin`）添加到你的 `PATH` 环境变量中，让你可以在任何地方直接运行通过 `pixi global install` 安装的命令。

::: warning
如果你希望新打开的终端不再自动加载 `pixi` 的环境（例如，避免潜在的命令冲突），可以使用以下命令
:::

如果你希望新打开的终端不再自动加载 `pixi` 的环境（例如，避免潜在的命令冲突），可以使用：

```sh
x pixi --deactivate
```

执行后，新启动的 Shell 将不会包含 `pixi` 的路径，全局安装的 `pixi` 工具也就无法直接运行了。

需要重新启用？运行 `x pixi --activate` 即可。

`x pixi` 将 `pixi` 的强大功能与 x-cmd 的便捷哲学相结合，提供了一个无缝、高效且用户友好的包管理解决方案。无论是初次接触 `pixi` 还是希望优化现有工作流，`x pixi` 都值得你一试。
