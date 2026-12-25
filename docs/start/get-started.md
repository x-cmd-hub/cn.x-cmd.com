---
url: /start/get-started.md
---

# 入门指南 🚀

欢迎使用 **X-CMD**！
X-CMD 是一款小巧而强大的 **命令行工具集**：

::::ul
:::li 🧩 内置模块
**100+ x-cmd 功能模块**，覆盖文件管理、网络工具、开发辅助等场景
:::
:::li 📦 包管理器
自带 **500+ 工具** 的包管理器，无需 root 即可使用
:::
:::li ☁️ AI 支持
集成 **云服务与 AI 模块**，一键调用大语言模型
:::
::::

## 三步快速上手

:::::ol
::::li 第一步 · 安装 X-CMD

在终端运行以下命令：

```sh
eval "$(curl https://get.x-cmd.com)"
```

安装过程会自动完成：
- ✅ 下载安装到 `~/.x-cmd.root`
- ✅ 创建必要目录
- ✅ 更新 `rc 文件`（如 `~/.bashrc`），加载 `x` 命令

:::tip 安装完成后
直接运行 `x` 命令即可使用，例如：
`x ip` · `x ping` · `x theme` · `x openai`
:::

👉 更多安装方式请看 [安装指南](/start/.md)、[x-install 入门指南](/install/get-started.md)
::::

::::li 第二步 · 自动补全

X-CMD 默认自带自动补全功能：
- 按 <kbd>Tab</kbd> 即可补全命令和选项
- 自动适配中/英文提示
- 资源包随 X-CMD 更新

手动更新补全资源：

```sh
x advise man update
```
::::

::::li 第三步 · 玩转命令行

**🎨 美化终端** 试试 130+ 个提示符主题：

```sh
x theme use dracula
```

**🌐 测试网络** 更直观的 `ping` 输出：

```sh
x ping bing.com
```

**📦 安装工具** 无需 root，直接安装 Python：

```sh
x pkg use python
```

**🤖 使用 AI** 调用 Gemini / OpenAI / DeepSeek / Grok / Ollama 等大语言模型：

```sh
# 交互式初始化配置
x chat --init

# 向大语言模型发送请求
@ "如何在 Docker 中设置持久化 MySQL？"
```
::::
:::::

## 更新与卸载

::::ul
:::li 更新 X-CMD
```sh
x upgrade
```
:::
:::li 卸载 X-CMD
```sh
x uninstall self
```
:::
::::

## 下一步

💡 **探索更多**：

::::ul
:::li [模块搜索](/mod/.md)
浏览 100+ 功能模块，像积木一样组合使用
:::
:::li [x-cmd 包搜索](/pkg/.md)
发现 500+ 安全验证的二进制工具
:::
:::li [安装命令搜索](/install/.md)
系统包管理器和第三方工具的安装方法合集
:::
::::

## FAQ

:::details 与 Carapace 的冲突 {open}

**冲突描述**：`carapace` 内置的 `x` 命令补全会覆盖 `x-cmd` 自身的补全。

**解决方案**：在 `~/.zshrc`、`~/.bashrc` 或 `elvish.rc` 中，确保 `x-cmd` 的加载顺序晚于 `carapace`。

更多信息：`x advise addon -h` 和 `x advise autoload -h`
:::

:::details 与 Zinit 插件的冲突 {open}
**冲突描述**：Zinit 包含一个名为 `x` 的插件，用于文件解压，与 `x-cmd` 冲突。

**解决方案**：
1. 禁用 Zinit 的 `x` 插件
2. 对 Zinit 的 `x` 插件进行重命名
3. 在 `~/.zshrc` 中，确保 `x-cmd` 在 `zinit` 之后加载

**未来计划**：我们正在探索允许用户自定义 `x-cmd` 的别名，但工作量较大，需要较长时间。
:::

:::details 与 X.org/Xquartz 的 `X` 命令冲突 {open}
**冲突描述**：在 macOS 等大小写不敏感文件系统中，`X.org/Xquartz` 的 `X` 命令可通过小写 `x` 调用，可能与 `x-cmd` 冲突。

**影响评估**：通常影响不大。`x-cmd` 的可执行文件命名为 `x-cmd`，未加载 x-cmd 环境时调用 `X` 会指向 `X.org`。只有当用户在脚本中明确使用小写 `x` 且 x-cmd 环境已加载时，才可能意外调用 x-cmd。

**解决方案**：在脚本中使用更明确的 `Xquartz` 命令。（`X` 实际上是 `Xquartz` 的软链接。）
:::
