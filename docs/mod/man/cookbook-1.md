---
url: /mod/man/cookbook-1.md
---

# x man - 增强版 man 命令

`x man` 命令是对标准 `man` 命令的增强，它提供了更便捷的 man page 查询和使用体验，包括使用 `fzf` 进行模糊搜索、使用 `mankier` 进行命令解释以及直接查找 tldr 页面等功能。


## 快速上手

```sh
x man ls          # 查看 ls 手册
x man git         # 查看 git 手册
```

## 基本用法

`x man` 命令的基本用法如下：

```bash
x man [OPTION] [keyword]
```

或者使用更简洁的语法：

```bash
x man :[keyword]
```

其中 `keyword` 为你要查找的命令或关键字。


## 主要功能

### 1. 使用 fzf 进行模糊搜索

`x man` 默认使用 `fzf` 提供交互式的 man page 列表，方便你快速找到目标文档。  无需任何参数，直接运行 `x man` 即可体验：

```bash
x man
```

<!-- ![x man fzf](/image/mod/xman_fzf.png)  *(此处应替换为实际截图)* -->
*(请替换 `/image/mod/xman_fzf.png` 为实际的截图文件路径)*


### 2. 直接查找 tldr 页面

使用 `:` 前缀可以快速查找 tldr 页面：

```bash
x man :ssh
```

这将直接显示 `ssh` 命令的 tldr 页面，提供简洁明了的命令使用说明。


### 3. 使用 mankier 解释命令

使用 `--explain` 或 `-e` 选项，可以使用 `mankier`  对命令进行更详细的解释：

```bash
x man -e ssh
```

这将使用 `mankier`  对 `ssh` 命令进行解释，提供更易于理解的说明。


### 4. 使用关键字搜索 man page

使用 `-k` 选项可以根据关键字搜索 man page：

```bash
x man -k disk
```

这将使用交互式 UI 列出所有包含 "disk" 关键字的 man page。


##  高级用法

###  自定义配置 (未来功能，此处仅作展望)

未来版本可能会支持自定义配置，例如指定 `fzf` 的主题或其他个性化设置。


##  总结

`x man` 命令通过整合 `fzf` 和 `mankier` 等工具，极大地提升了 man page 的查找和使用效率。  无论是快速查找命令文档，还是深入理解命令用法，`x man` 都能提供便捷的解决方案。
请访问 [https://x-cmd.com/mod/man](https://x-cmd.com/mod/man) 获取更多信息。


