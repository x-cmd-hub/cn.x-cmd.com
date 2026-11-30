---
url: /mod/find.md
---
# x find

100% 兼容原生 find 表达式，自动剪枝噪音目录以加速搜索。默认排除隐藏目录，以及 node_modules 和 __pycache__。搜索根目录为 $HOME 时，自动排除平台系统目录以避免权限弹窗。


::: tip
注意！请使用三个维度管理 prune：(1) 隐藏目录——主要噪声来源，默认全部排除，通过 --unhide 放行指定目录；(2) 非隐藏目录，默认排除 node_modules、__pycache__，可通过 --prune 追加；(3) 搜索根目录为 $HOME 时，自动排除平台目录（macOS: Applications/Library 等）避免权限弹窗，可用 --no-homeprune 关闭。
:::

::: tip
--prune 和 --unhide 支持 : 分隔多值：--prune vendor:venv 等同于 --prune vendor --prune venv。
:::

::: tip
在 git 项目中，优先使用 git ls-files 和 git grep 进行更高效的索引搜索。全局搜索可使用 mdfind (macOS) 或 locate (Linux)。
:::

::: tip
使用 x bfind 进行 BFS（广度优先）搜索 — 共享排除规则，结果按深度排序（浅层优先）。默认 3 层，可用 -d 调整。
:::

::: tip
原理：find ROOT ! \( [隐藏目录控制] -prune -o &lt;排除项1&gt; -prune -o &lt;排除项2&gt; -prune ... \) [用户表达式]。三维是思维框架——--prune 接受任何目录名（含隐藏目录），生成独立的排除条件。若 --unhide 和 --prune 同时指向同一隐藏目录，该目录仍会被排除。
:::


## 例子

搜索 .ts 文件（自动排除隐藏目录和噪音）

```sh
x find . -name "*.ts"
```

放行 .vscode .claude，找 json

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

追加排除 build 和 release 目录

```sh
x find --prune build:release -- . -name "*.go"
```

HOME 找 json，关闭 HOME 排除

```sh
x find --no-homeprune ~ -name "*.json"
```

重设 prune 列表，排除 release 和 build 两个目录

```sh
x find --reset-prune --prune release:build -- . -name "*.log"
```

三维全关，等同 raw find

```sh
x find --unhide-all --reset-prune --no-homeprune -- . -name "*.ts"
```

## 使用

```sh
x find
```