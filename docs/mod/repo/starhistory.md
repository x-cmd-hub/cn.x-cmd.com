---
url: /mod/repo/starhistory.md
---
# x repo starhistory

输出仓库 star 历史的 TSV（date\tcount），写到 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv 并打印到 TTY


::: tip
owner 仓库：走 stargazers 全量，按 starredAt 日期分桶取最大序号 —— 完整历史。非 owner 仓库自动降级：只记当前 stargazer_count + 今天日期，后续运行累积成时间序列。
:::

::: tip
文件不存在 = rebuild 模式；文件存在 = append 模式（fetch 当前 stargazer_count 加一行 today）。同一 date 多次 append 时保留 max count。
:::


## 例子

首次跑：rebuild 模式，walk 全量 stargazers，输出完整历史到 TTY + 写文件

```sh
x repo starhistory x-bash/repo
```

后续跑：append 模式，加一行 today 的 stargazer_count

```sh
x repo starhistory x-bash/repo
```

强制 rebuild（覆盖现有文件）

```sh
x repo starhistory --rebuild x-bash/repo
```

## 使用

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--rebuild` | 强制重新走 stargazers 全量重建（覆盖 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv）；不传则 append 模式 |
| `-h` | 查看 starhistory 帮助 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | 仓库 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 会被剥离 |


### x repo starhistory id

仓库 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 会被剥离


- **使用**:

```sh
x repo starhistory id
```