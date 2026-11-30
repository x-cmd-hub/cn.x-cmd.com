---
url: /mod/git/i.md
---
# x git i

当前仓库 issue 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x git i ls](#x-git-i-ls) | 列出当前仓库的 issue |
| [x git i create](#x-git-i-create) | 为当前仓库添加issue |
| [x git i reopen](#x-git-i-reopen) | 重新打开当前仓库已关闭的 issue |
| [x git i edit](#x-git-i-edit) | 编辑当前仓库的 issue |
| [x git i close](#x-git-i-close) | 关闭当前仓库的 issue |
| [x git i open](#x-git-i-open) | 用浏览器打开当前仓库的 issue 管理页面 |


### x git i ls

列出当前仓库的 issue


- **使用**:

```sh
x git i|issue ls
```

### x git i create

为当前仓库添加issue


- **使用**:

```sh
x git i|issue create
```

### x git i reopen

重新打开当前仓库已关闭的 issue


- **使用**:

```sh
x git i|issue reopen <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号 |


### x git i edit

编辑当前仓库的 issue


- **使用**:

```sh
x git i|issue edit
```

### x git i close

关闭当前仓库的 issue


- **使用**:

```sh
x git i|issue close
```

### x git i open

用浏览器打开当前仓库的 issue 管理页面


- **使用**:

```sh
x git i|issue open
```