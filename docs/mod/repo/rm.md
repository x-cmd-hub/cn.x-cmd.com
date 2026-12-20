---
url: /mod/repo/rm.md
---
# x repo rm

删除仓库：先用 git worktree remove 移除所有 worktree，再删除裸库（危险操作，裸库是提交的唯一副本）

## 使用

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-h` | 查看 rm 帮助 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | 仓库 id（如 x-bash/repo） |


### x repo rm id

仓库 id（如 x-bash/repo）


- **使用**:

```sh
x repo rm id
```