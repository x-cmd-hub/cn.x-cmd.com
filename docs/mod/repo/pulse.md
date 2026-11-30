---
url: /mod/repo/pulse.md
---
# x repo pulse

输出仓库 9 列指标快照 TSV 到 TTY 并写入 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv，bucket 含 10 个年点 + 12 个月点 + 31 个日点


::: tip
与 card 的区别：card 输出「过去 N 天的窗口 delta」，pulse 输出「历史某日的快照计数」。前者增量，后者时序。
:::

::: tip
任意仓库可用（不要求 owner）。GraphQL 拆 6 个 round-trip（4 search 桶 + metadata），单次 rebuild ≈ 6 次 HTTP。append 模式仅生成 today 一行。
:::

::: tip
commit 列目前为 0 占位（/stats/commit_activity 未在本次重构接入）。后续 story 单独补。
:::

::: tip
文件不存在 = rebuild 模式；文件存在 = append 模式。同一 date 重复 append 时 dedup 保留原行。
:::


## 例子

首次跑：rebuild 模式，写入 53 个 bucket 点的快照

```sh
x repo pulse x-bash/repo
```

后续跑：append 模式，加一行 today 的快照

```sh
x repo pulse x-bash/repo
```

非 owner 仓库也可用：snapshot 完全靠 search API delta 反推

```sh
x repo pulse BurntSushi/ripgrep
```

## 使用

```sh
x repo pulse [FLAGS] [SUB_COMMAND]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-h` | 查看 pulse 帮助 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x repo pulse id](#x-repo-pulse-id) | 仓库 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 会被剥离 |


### x repo pulse id

仓库 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 会被剥离


- **使用**:

```sh
x repo pulse id
```