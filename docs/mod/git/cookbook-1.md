---
url: /mod/git/cookbook-1.md
---

# x git - Git 命令增强工具

作为开发者，你是否每天都在和 Git 打交道？`x git` 在原生 Git 的基础上增加了一系列实用功能，让你的 Git 工作流更加高效。

## 快速上手

```sh
x git status          # 查看状态
x git br              # 查看分支
x git lg              # 查看提交历史
```

## 常用操作增强

告别繁琐的 Git 操作：

::::ul
:::li `x git undo`
撤销上一步操作，无论是暂存还是提交，都能轻松回退
:::

:::li `x git recent`
查看最近访问过的分支，快速切换
:::

:::li `x git clean`
清理未跟踪文件，支持交互式选择
:::
::::

## 交互式操作

借助 fzf 进行交互式选择：

```sh
x git add -p          # 交互式暂存
x git br fz           # 交互式选择分支
x git checkout fz     # 交互式切换
```

## 提交模板

规范提交信息，从模板开始：

```sh
x git commit          # 使用模板提交
x git cm "fix: bug"   # 快速提交
```

## 增强日志

查看更直观的提交历史：

```sh
x git lg
```

## 别名一览

| 命令 | 说明 |
|------|------|
| `x git st` | status |
| `x git br` | branch |
| `x git co` | checkout |
| `x git lg` | 增强日志 |

::: tip
`x git` 完全兼容原生 Git 命令，你可以自由选择使用增强功能还是原生命令。
:::
