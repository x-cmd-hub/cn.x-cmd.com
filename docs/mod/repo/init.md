---
url: /mod/repo/init.md
---
# x repo init

把空裸库推进到 initialized 状态：scaffold 一份最小 README，commit 后 push 到 main，再 attach 默认 wt

## 使用

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-h` | 查看 init 帮助 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | 仓库 id（如 x-bash/repo）；裸库不存在则先 clone --bare |


### x repo init id

仓库 id（如 x-bash/repo）；裸库不存在则先 clone --bare


- **使用**:

```sh
x repo init id
```