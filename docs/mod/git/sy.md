---
url: /mod/git/sy.md
---
# x git sy

git 命令同步操作

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x git sy track](#x-git-sy-track) | 同步跟踪并连接远程分支 |
| [x git sy pull](#x-git-sy-pull) | 同步拉取远程 |
| [x git sy push](#x-git-sy-push) | 同步推送远程 |
| [x git sy run](#x-git-sy-run) | 同步远程仓库 |


### x git sy track

同步跟踪并连接远程分支


- **使用**:

```sh
x git sy|sync track <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 本地分支 |
| `#2` | 远程分支 |


### x git sy pull

同步拉取远程


- **使用**:

```sh
x git sy|sync pull <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 远程仓库的名称 |


### x git sy push

同步推送远程


- **使用**:

```sh
x git sy|sync push <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 远程仓库的名称或 url |


### x git sy run

同步远程仓库


- **使用**:

```sh
x git sy|sync run [FLAGS] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 远程仓库的名称或 url |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--clean`, `-c` | 如果当前有未提交的更改，将其保存到 stash |
