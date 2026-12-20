---
url: /mod/repo/init.md
---
# x repo init

把裸库推进到 initialized 状态：裸库不存在则按需创建（远端可 clone 则 clone，否则本地新建），scaffold 一份最小 README，commit 后 push 到 main，再 attach 默认 wt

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
| [x repo init id](#x-repo-init-id) | 仓库 id（如 x-bash/repo）；裸库不存在则按需创建 |


### x repo init id

仓库 id（如 x-bash/repo）；裸库不存在则按需创建


- **使用**:

```sh
x repo init id
```