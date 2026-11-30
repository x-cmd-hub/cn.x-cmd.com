---
url: /mod/abox/rebuild.md
---
# x abox rebuild

从 ubuntu 基础镜像重建 abox 镜像，跳过缓存


::: tip 预装 curl、jq、sqlite3、git、openssh、tmux、doas，并通过 --xenv 安装 claude-code、codex、opencode。
使用 --no-cache 强制 apt 层与 xenv 安装全部重新执行。
:::


## 例子

强制重建 abox 镜像

```sh
x abox rebuild
```

## 使用

```sh
x abox rebuild
```