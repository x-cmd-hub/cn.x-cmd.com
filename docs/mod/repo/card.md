---
url: /mod/repo/card.md
---
# x repo card

为仓库生成评分卡：1 次 GraphQL（合并 16 个 search 计数）+ 1 次 REST /stats/commit_activity，默认 --auto（TTY 表格 / 管道 YAML），全程 API，不碰本地 clone


::: tip
`--verbose` 直接复用 `x repo loc`：TTY 下在评分卡后追加同一张 CODE 表，YAML 下追加 `loc:` / `locTotal:` / `locPath:` 段（改名是为了不和 card 自己的 `total:` 撞段）。不加此选项时 card 依然全程只走 API、不碰磁盘。
:::

::: tip
不再触碰本地 clone：head / lastCommit / commit 数 全部走 GitHub API，仓库还没 clone 时也能直接跑，不用先 `x repo <id>` 拉一份到本地。
:::

::: tip
管道/重定向输出为 YAML；YAML 1.2 是 JSON 的超集（对这些标量字段而言），下游按字段抽取可以走 `yq`：例如 `x repo card x-cmd/install | yq '.popularity'`。
:::

::: tip
YAML 分段：`about:`（描述 / license / homepage / head / latest ver / 采集时刻）、`timeline:`（创建 / 最后提交 / 最后发布日）、`popularity:`（star / watcher / fork / release / contributor / pullRequest / issue）、`language:` + `totalLine`（linguist 字节构成）、`recent:`（last30d/60d/90d/180d/360d/720d 六个窗口的 release / 合并 PR / open PR / closed issue / open issue / commit 计数）、`total:`（同样六项指标的全量历史数）。
:::

::: tip
**窗口指标怎么读**：`mergedPR` / `openPR` / `closedIssue` / `openIssue` 四项都按**创建时间**筛（`created:>since`），而 open / merged / closed 是**查询当下**的状态，不是窗口末尾那一刻的快照。所以 `last180d openPR: 47` 读作「180 天内创建的 PR 中现在还开着 47 个」，而不是「180 天前有 47 个 open」。推论：`openPR` / `openIssue` 是存量而非流量，窗口拉长会单调递增并收敛到当前 open 总数（即 `total:` 那一行）；`mergedPR + openPR + 关闭但未合并 = 该窗口创建的 PR 总数`，三者互斥但不互补。
:::

::: tip
**GitHub 认证**：card 需要 token 才能稳（未鉴权时 GraphQL 降到 60 req/h）。优先 `gh auth login` 后由 `gh auth token` 提供；也可设置 `$GH_TOKEN` 或 `$GITHUB_TOKEN`。
:::


## 例子

基本用法: 默认 --auto，TTY 输出彩色表格，管道/重定向输出 YAML（6 个固定窗口 + total 行）

```sh
x repo card jqlang/jq
```

带代码行数: 追加 x repo loc 的统计结果（唯一会落盘的路径）

```sh
x repo card --verbose jqlang/jq
```

抽取 popularity 段: yq 拿结构化数据

```sh
x repo card x-cmd/install | yq '.popularity'
```

YAML 文件落地: --yml 锁定裸 YAML，重定向到文件供后续工具消费

```sh
x repo card --yml x-cmd/install > card.yml
```

## 使用

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--days` |  | 追加一个自定义天数的统计窗口（默认 90；30/60/180/360/720 五个窗口恒在，重复值会被去掉） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tty` | 强制以彩色表格形式输出 |
| `--yml` | 强制输出裸 YAML |
| `--auto` | 自动选择输出格式（默认；TTY 走 --tty，管道/重定向走 --yml） |
| `--verbose`, `-v` | 追加 x repo loc 的代码行数统计（会 clone/更新本地仓库，是 card 唯一落盘的路径） |
| `-h` | 查看 card 帮助 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | 仓库 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 会被剥离 |


### x repo card id

仓库 id（如 x-cmd/install）；接受 owner/repo、gh/owner/repo、github.com/owner/repo；末尾 @wtname 会被剥离


- **使用**:

```sh
x repo card id
```