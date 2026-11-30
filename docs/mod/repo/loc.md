---
url: /mod/repo/loc.md
---
# x repo loc

统计本地克隆的代码行数（tokei）


::: tip
与 `x repo card` 的分工：card 全程只走 API、不碰磁盘；loc 是唯一会 clone/更新并读工作区的路径。两者的语言统计口径也不同 —— card 的 `language:` 是 GitHub linguist 的**字节数**（默认分支），loc 是本地工作区的**物理行数**，linguist 会跳过 vendored/generated 目录而 tokei 照数，所以对不上是正常的。
:::

::: tip
`total.code` 是 tokei 自己的 Total，**不等于**各语言行数之和：嵌在其他文件里的代码（Markdown 代码块等）计入 Total，但不计入宿主语言的顶层计数。Total 才是「这个仓库多少行」的答案，因此原样输出，没有替换成看起来更整齐的求和。
:::

::: tip
仓库有未提交改动时更新会失败（merge 被挡），此时不会中断，而是按磁盘现状统计，YAML 里多一行 `stale: true`，表格头部也会标注 `(not refreshed)`。`<id>@<wtname>` 形式则从不触发更新，直接统计该 worktree 的当前状态。
:::


## 例子

基本用法: 默认 --auto，TTY 输出彩色表格，管道/重定向输出 YAML

```sh
x repo loc jqlang/jq
```

抽取合计: yq 拿 code / comments / blanks / files

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

统计某个 worktree: @&lt;wtname&gt; 直接指向对应工作区，且不会触发更新

```sh
x repo loc x-bash/repo@feat~auth
```

## 使用

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tty` | 强制以彩色表格形式输出 |
| `--yml` | 强制输出裸 YAML |
| `--auto` | 自动选择输出格式（默认；TTY 走 --tty，管道/重定向走 --yml） |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | 仓库 id；与 x repo 其他子命令同款解析，支持 owner/repo、gh/owner/repo、/ 前缀模糊匹配、以及 &lt;id&gt;@&lt;wtname&gt; 指向某个 worktree |


### x repo loc id

仓库 id；与 x repo 其他子命令同款解析，支持 owner/repo、gh/owner/repo、/ 前缀模糊匹配、以及 &lt;id&gt;@&lt;wtname&gt; 指向某个 worktree


- **使用**:

```sh
x repo loc id
```