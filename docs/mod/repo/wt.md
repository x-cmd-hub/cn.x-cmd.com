---
url: /mod/repo/wt.md
---
# x repo wt

管理 worktree：创建或 attach（默认）、显式 create、列出（ls）、删除（rm）；仅做 worktree 层面的包装，不参与 git fetch/merge

## 例子

默认: 在 feat/auth 上创建或 attach（缺则从 HEAD 新建，存在则 attach）

```sh
x repo wt x-bash/repo feat/auth
```

列出 worktree: 裸库 + 默认 wt + 额外的 wt

```sh
x repo wt ls x-bash/repo
```

优雅删除: git worktree remove；不要手动 rm -rf

```sh
x repo wt rm x-bash/repo feat/auth
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | 为 &lt;id&gt; 在 &lt;branch&gt; 上创建 worktree（显式 create）；等价于默认形式 x repo wt &lt;id&gt; &lt;branch&gt; |
| [x repo wt ls](#x-repo-wt-ls) | 列出 &lt;id&gt; 仓库的所有 worktree（裸库 + 默认 wt + 额外的 wt；裸库自己不出现在 git worktree list 里） |
| [x repo wt rm](#x-repo-wt-rm) | 优雅删除 &lt;id&gt; 上名为 &lt;branch&gt; 的 worktree；走 git worktree remove，bare 的 worktrees/ 登记表自动同步；不要手动 rm -rf |


### x repo wt create

为 &lt;id&gt; 在 &lt;branch&gt; 上创建 worktree（显式 create）；等价于默认形式 x repo wt &lt;id&gt; &lt;branch&gt;


- **使用**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库 id，可带 / 前缀走 fuzzywhich |
| `#2` | 要在其上创建或 attach worktree 的分支名；缺则从 HEAD 新建，存在则 attach |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-h` | 查看 create 帮助 |


### x repo wt ls

列出 &lt;id&gt; 仓库的所有 worktree（裸库 + 默认 wt + 额外的 wt；裸库自己不出现在 git worktree list 里）


- **使用**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库 id，可带 / 前缀走 fuzzywhich |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-h` | 查看 ls 帮助 |


### x repo wt rm

优雅删除 &lt;id&gt; 上名为 &lt;branch&gt; 的 worktree；走 git worktree remove，bare 的 worktrees/ 登记表自动同步；不要手动 rm -rf


- **使用**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库 id，可带 / 前缀走 fuzzywhich |
| `#2` | 要删除的 worktree 对应分支名；必须对应已 attach 的 worktree，否则 git 报错 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-h` | 查看 rm 帮助 |
