---
url: /mod/git/clone.md
---
# x git clone

完整克隆，支持所有选项，克隆后自动应用 gitconfig


::: tip `clone` 是完整功能的克隆命令，支持所有 git clone 选项。
克隆后会自动进入目录并应用 `x git config apply`。

支持多种快捷 URL 格式：
- `:gh/user/repo` → git@github.com:user/repo
- `:gt/user/repo` → git@gitee.com:user/repo
- `:gl/user/repo` → git@gitlab.com:user/repo
- `repo` → 使用默认 owner 自动补全
:::


## 使用

```sh
x git clone <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库路径或 URL（支持 :gh/:gt/:gl 短名） |
| `#2` | 目录 |
