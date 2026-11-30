---
url: /mod/brew.md
---
# x brew

用于 macOS 和 Linux 包管理的增强型 Homebrew 命令封装。

提供方便的子命令用于安装、列出软件包、管理镜像、代理和分析。

## 例子

示例: 以 TUI 应用方式选择需要安装的软件

```sh
x brew
```

示例: 使用 brew 安装多个软件包

```sh
x brew install curl wget git
```

示例: 列出所有已安装的软件包

```sh
x brew ls
```

示例: 列出所有可安装的 Homebrew cask

```sh
x brew lr --casks
```

示例: 设置 Homebrew 使用的清华源

```sh
x brew mirror set tuna
```

示例: 禁用 brew 分析以减少潜在的隐私风险

```sh
x brew analytics off
```
## 介绍



brew 模块致力于增强 brew 用户在命令行中的使用体验。它额外为用户提供了一些实用的功能，如更改 Homebrew 下载源、代理、查看软件下载数据。



## 保护隐私，关闭 Homebrew 的 跟踪分析



Homebrew 默认会[收集用户的使用数据](https://docs.brew.sh/Analytics)（软件安装、卸载、更新等操作数据），以便于更好的优化软件的安装和使用体验。对此我们建议用户关闭这个功能，以保护自己的隐私。


```bash
x brew a off
```



## 增强功能


1. `x brew mirror` :  用于管理 Homebrew 镜像源，可以帮助用户在阿里、清华、中科大等多个镜像源之间切换。
2. `x brew proxy` : 与 mirror 不同的是，proxy 是用于设置 Homebrew 的代理，可以设置全局代理，也可以设置仅对当前 Shell 有效的代理。
3. `x brew analytics data` :
   - 通过 [Homebrew Formulae](https://formulae.brew.sh/analytics/) 网站作为数据来源，获取 Homebrew 官方统计的软件下载量数据。
   - 可以通过 `--json|--csv` 等参数输出 JSON 或 CSV 格式的数据。
   - 默认情况下会以 TUI 的形式打开 x-cmd 专用的 csv app ，我们会将数据以表格的形式，并默认以下载量从大到小进行排序。
4. `x brew` | `x brew analytics` : 当然，你也可以什么都不用输入，直接使用 `x brew` 或 `x brew analytics` 来通过交互式 UI 来选择需要安装的应用以及查看应用的下载量数据。

## 使用

```sh
x brew
```