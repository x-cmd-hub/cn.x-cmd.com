---
url: /mod/git/cl.md
---
# x git cl

轻量克隆，跳过 LFS 大文件下载


::: tip `cl` 是 `clone` 的轻量版本，设置 GIT_LFS_SKIP_SMUDGE=1 跳过 LFS 文件下载。
适合快速浏览仓库代码，不需要大文件的情况。

需要完整克隆（包括 LFS 文件）请使用 `clone`。
:::


## 例子

示例: 轻量克隆 GitHub 仓库，跳过 LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

## 使用

```sh
x git cl <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库路径或 URL（支持 :gh/:gt/:gl 短名） |
| `#2` | 目录 |
