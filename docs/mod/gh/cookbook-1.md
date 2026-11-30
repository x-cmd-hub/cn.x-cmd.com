---
url: /mod/gh/cookbook-1.md
---

# 基本使用


::: tip
为何再造轮子 ? 相比 gh 有什么优势
:::

1. `x gh` 在内部使用了很久 ( 2021 年 ), 集成了很多功能.
2. 体积更轻, 集成在 x-cmd 的 1MB 的安装包里; 仅依赖 curl
3. 我们希望更一致的 TUI 和交互, 我们用同样的设计完成 gitlab, gitee, codeberg, gitea, forgejo 的 CLI

## x-cmd 的 pkg 引入了 gh 这个包

注意, x-cmd 同时支持用户方便使用官方 gh 命令:

::::ul
::: li 长期启用官方 `gh`

```bash
x env use gh
```
:::

::: li 临时试用 `gh`

```bash
x env try gh  # 或者仅在当前 session 激活
```
:::
::::
