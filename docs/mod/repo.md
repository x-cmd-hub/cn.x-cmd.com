---
url: /mod/repo.md
---
# x repo

为 AI agent 统一管理代码仓库克隆路径（默认 ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;，跨 agent 共享）


::: tip
除非用户另行指定或已有惯例，新克隆均按默认布局放置——便于多 agent 复用、`x repo` 发现，以及后续同步与共享缓存加速。
:::

::: tip
不带格式选项时，交互终端以 csv app 浏览，管道或重定向则以 TSV 输出。
:::

::: tip
裸库存远端状态（refs/remotes/origin/*），worktree 存本地状态（refs/heads/*）；update 先 fetch 到前者，再让每个 wt 快进，并把各 wt 的分支推到远端；wt 有未提交改动时会先问再推（非交互环境则跳过并报告）。
:::

::: tip
打开 tmux：`x repo t <id>` 或 `x tmux repo <id>`，session 名按 `<provider>/<owner>/<name>` 命名（github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb）。
:::


## 例子

默认: 解析后 cd 进本地仓库；不存在则 update 克隆

```sh
x repo x-bash/repo
```

示例: 列出所有已克隆的仓库

```sh
x repo ls
```

原始路径: provider/org/repo 格式，适合脚本处理

```sh
x repo ls --raw
```

TSV 格式: 带表头，适合管道和 awk 处理

```sh
x repo ls --tsv
```

CSV 格式: 适合表格软件和数据库导入

```sh
x repo ls --csv
```

解析 owner/name 为本地路径 (owner 含 sh, name 含 re)

```sh
x repo which sh/re
```

which 的模糊模式: 前缀 / 走 fuzzywhich 解析

```sh
x repo which /sh/re
```

which 的 wt 模式: @&lt;wtname&gt; 直接解析到对应 worktree 路径（wtname 可以是 branch / tag / SHA / agent 名 / issue id）

```sh
x repo which x-bash/repo@feat~auth
```

显式 cd: 与默认 x repo &lt;name&gt; 等价

```sh
x repo cd x-bash/repo
```

fresh 简写 (fe): 解析后用 fresh 编辑器打开

```sh
x repo fe x-bash/repo
```

code 简写 (c): 解析后用 vscode 打开; 不存在则 update 克隆

```sh
x repo c x-bash/repo
```

tmux 简写 (t): 打开（或新建）session :gh/x-bash/repo

```sh
x repo t x-bash/repo
```

批量: 对每个 id 解析后 clone 或 update 一次

```sh
x repo update x-bash/repo x-bash/brew
```

多仓工作面准备: 每个 id clone 或 update 一次，并打印解析路径供 ../&lt;sibling&gt; 引用

```sh
x repo prepare x-bash/repo x-bash/wsl
```

仓库评分卡: 1 次 GraphQL（合并 16 个 search 计数）+ 1 次 REST /stats/commit_activity，输出 about/timeline/popularity/language/recent 五段，全程 API 不碰本地 clone

```sh
x repo card x-cmd/install
```

评分卡 + 代码行数: 在 card 之后追加 loc 的 CODE 表（会 clone/更新仓库）

```sh
x repo card --verbose jqlang/jq
```

代码行数: clone/更新后用 tokei 统计，按 code 降序列出各语言的 code/comments/blanks/files

```sh
x repo loc jqlang/jq
```

默认形式: 在 feat/auth 分支上创建或 attach worktree（分支不存在则从 HEAD 新建，存在则 attach）

```sh
x repo wt x-bash/repo feat/auth
```

列出该仓库的所有 worktree（裸库 + 默认 wt + 额外的 wt）

```sh
x repo wt ls x-bash/repo
```

优雅删除 worktree（走 git worktree remove，bare 的 worktrees/ 登记表同步更新）

```sh
x repo wt rm x-bash/repo feat/auth
```

复盘 wt 路径: x repo which &lt;id&gt;@&lt;wtname&gt; 直接解析到对应 worktree

```sh
x repo which x-bash/repo@feat~auth
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x repo ls](/mod/repo/ls.md) | 列出所有已克隆的代码仓库 |
| [x repo which](/mod/repo/which.md) | 将 owner/name 或 provider/owner/name 解析为本地克隆路径（前缀 / 走 fuzzywhich 模糊匹配） |
| [x repo cd](/mod/repo/cd.md) | 解析后 cd 进本地仓库路径（不存在则 update 克隆再 cd） |
| [x repo fresh](/mod/repo/fresh.md) | 解析后用 fresh 编辑器打开本地仓库 |
| [x repo code](/mod/repo/code.md) | 解析后用 vscode 打开本地仓库（不存在则 update 克隆再打开） |
| [x repo tmux](/mod/repo/tmux.md) | 解析后打开 tmux session（命名规则与 x tmux repo 一致，见 tip） |
| [x repo update](/mod/repo/update.md) | 解析每个 id；本地存在则更新所有 worktree 并把各自分支推到远端，不存在则 clone；接受多个 id |
| [x repo prepare](/mod/repo/prepare.md) | 为多仓协作准备本地工作面；每个 id clone 或 update 一次，并打印解析路径 |
| [x repo card](/mod/repo/card.md) | 为仓库生成评分卡：1 次 GraphQL（合并 16 个 search 计数）+ 1 次 REST /stats/commit_activity，默认 --auto（TTY 表格 / 管道 YAML），全程 API，不碰本地 clone |
| [x repo starhistory](/mod/repo/starhistory.md) | 输出仓库 star 历史的 TSV（date\tcount），写到 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv 并打印到 TTY |
| [x repo pulse](/mod/repo/pulse.md) | 输出仓库 9 列指标快照 TSV 到 TTY 并写入 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv，bucket 含 10 个年点 + 12 个月点 + 31 个日点 |
| [x repo init](/mod/repo/init.md) | 把裸库推进到 initialized 状态：裸库不存在则按需创建（远端可 clone 则 clone，否则本地新建），scaffold 一份最小 README，commit 后 push 到 main，再 attach 默认 wt |
| [x repo rm](/mod/repo/rm.md) | 删除仓库：先用 git worktree remove 移除所有 worktree，再删除裸库（危险操作，裸库是提交的唯一副本） |
| [x repo loc](/mod/repo/loc.md) | 统计本地克隆的代码行数（tokei） |
| [x repo wt](/mod/repo/wt.md) | 管理 worktree：创建或 attach（默认）、显式 create、列出（ls）、删除（rm）；仅做 worktree 层面的包装，不参与 git fetch/merge |
