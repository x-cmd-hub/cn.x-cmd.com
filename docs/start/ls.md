---
url: /start/ls.md
---

# ls -- 文件浏览

文件浏览和管理是高频操作，x-cmd 除了收录 yazi、eza、lf、ranger，还开发了仅依赖 shawk 的 `ls`、`stat`，以及基于 fzf 的 `ll`。

不同工具适用于不同场景，建议根据实际需求选择。

## x-cmd 模块

::::ul
:::li ls 模块
- 只依赖 shell/awk，无第三方依赖
- 安装 x-cmd 1MB 核心包即可使用
- 适合目录较深的浏览，如 Java 项目源码目录
:::

:::li stat 模块
- 只依赖 shell/awk
- 查看文件详细状态
:::

:::li ll 模块
- 依赖 fzf（自动下载）
- 适合大量文件的文件夹中搜索定位
- 方向键快速前进后退
- 利用通用工具预览数据（jq、yq、bat 等）
:::
::::

## pkg 工具

### eza

eza 是 exa 的后继项目，Rust 编写，支持多种浏览模式。

```bash
x eza
```

```bash
x env use eza
eza
```

### yazi

```bash
x yazi
```

Rust 编写的终端文件管理器。

### lf

```bash
x lf
```

或

```bash
x env use lf
lf
```

### ranger

Python 编写的文件管理器。

## 扁平化文件定位

- **find**：传统查找命令
- **fd**：更友好的 find 替代
- **rg**：递归搜索文件内容

## 生成目录树

### tree 命令

```bash
x cosmo tree
```

### eza --tree

```bash
x eza --tree
x eza -T
```

## 总结

不同场景选择不同工具：

| 场景 | 推荐工具 |
|------|----------|
| 轻量浏览 | ls、stat |
| 大量文件搜索 | ll |
| 现代列表 | eza |
| 完整文件管理器 | yazi、lf、ranger |
| 目录树 | tree、eza -T |
| 文件查找 | fd、rg |

x-cmd 降低安装门槛，用户可更自由地根据场景选择合适工具。
