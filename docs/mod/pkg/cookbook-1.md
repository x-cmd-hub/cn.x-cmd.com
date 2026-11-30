---
url: /mod/pkg/cookbook-1.md
---

# x pkg - 命令行工具下载与管理

还在为安装命令行工具而发愁？不想使用复杂的包管理器？`x pkg` 正是为你准备的！500+ 精选工具，无需 root 权限，一键安装即用。

## 快速上手

安装工具，只需一行：

```sh
x pkg install jq       # 安装 jq
x pkg install fzf     # 安装 fzf
x pkg install bat     # 安装 bat
```

## 三种使用模式

`x pkg` 为你提供了灵活的使用方式：

::::ul
:::li 直接执行
不安装，直接调用，不污染环境
```sh
x jq '.foo' data.json
```
:::

:::li 会话使用
当前 shell 会话可用
```sh
x pkg try jq
jq '.foo' data.json
```
:::

:::li 全局安装
永久加入 PATH，所有 Shell 可用
```sh
x pkg use jq
jq '.foo' data.json
```
:::
::::

## 工具搜索

不知道有没有需要的工具？先搜索：

```sh
x pkg search json      # 搜索 JSON 相关工具
x pkg search git       # 搜索 Git 相关工具
x pkg ls               # 列出所有可用工具
```

## 工具管理

安装后的管理同样简单：

```sh
x pkg ls installed     # 查看已安装
x pkg rm <tool>        # 卸载工具
x pkg upgrade          # 升级工具
```

## 工具分类

`x pkg` 精选了各类常用工具：

*   **开发工具**：git, docker, kubectl
*   **文本处理**：jq, yq, fzf, bat
*   **系统工具**：htop, btop, curl, wget
*   **网络工具**：httpie, curlie

::: tip
所有工具都经过测试和优化，确保在不同平台上都能稳定运行。无需担心依赖问题！
:::
