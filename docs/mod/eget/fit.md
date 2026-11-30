---
url: /mod/eget/fit.md
---
# x eget fit

按 platform/runtime slot 输出每个槽的最佳 asset（per-slot 路由）


::: tip 每行一个 slot：`platform/<os>/<arch>`（6 个：darwin/linux/win × arm64/x64）
加 `runtime/<type>`（cross-platform：pex whl jar pyz js sh py crate wasm）

加 `runtime/<type>/<x64|arm64>`（OS-bound：rpm deb dmg msi apk appimage flatpak snap pkg.tar.zst .node）。

空槽不输出（项目没发对应平台 asset 时该行不出现）。每个 runtime slot 选 smallest asset（self-contained / noarch 通常最小）。

评分：platform/* 走 BISCORING（0-100+，threshold=5），runtime/* 固定 0（runtime 不参与跨平台评分）。

是 `x eget assetfit` 的"反向" —— assetfit 是 per-asset 视角（每个 asset 一个 label），fit 是 per-slot 视角（每个 slot 一个 asset）。

独立诊断，不影响 `download` / `use` / `snap` / `resolve` 实际选 asset。
:::


## 例子

ripgrep 在 6 平台 + runtime slot 的最佳 asset

```sh
x eget fit BurntSushi/ripgrep
```

h5i 缺哪些平台 (empty slot 是不输出)

```sh
x eget fit h5i-dev/h5i
```

yml 输出（含 collectedAt 包装，给 stat 工具聚合用）

```sh
x eget fit --yml BurntSushi/ripgrep
```

## 使用

```sh
x eget fit [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-t`, `--tag` | 指定 release 版本标签 |
| `--pre-release` | 允许预发布版本（无 --tag 时生效） |
