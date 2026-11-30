---
url: /mod/eget/assetfit.md
---
# x eget assetfit

per-asset 视角 —— 每个 asset 打一个 fit 标签（platform slot 或 runtime slot）


::: tip 每个 asset 一行，fit 列是单一 label（不是 `+` 连接的多 label）。
三种 label 形式：
  - `platform/<os>/<arch>` —— 单一平台（如 `platform/darwin/arm64`）
  - `platform/<os>/universal` —— 真正跨 arch 的 fat/universal binary（文件名含 `universal` 关键字或同时含两个 arch token）
  - `runtime/<type>` 或 `runtime/<type>/<arch>` —— 包/解释器格式（rpm/deb/dmg/whl/jar/pex/wasm 等）

与 `x eget fit` 关系：fit 是 per-slot 视角（每 slot 一 asset），assetfit 是 per-asset 视角（每 asset 一 label）。同一个 release 在两边能看到不同切片。

yml 默认是 flat array（每 asset 一行），跟 tsv 字段一致；`--verbose` 走 envelope `eget/collectedAt/assets[]`。

给 stat 工具的"asset-level coverage"统计用：哪些项目发哪些 runtime、哪些项目有 universal binary、等等。
:::


## 例子

ripgrep 每个 asset 标 fit (platform slot)

```sh
x eget assetfit BurntSushi/ripgrep
```

7zip 含 .msi / .tar.xz，每 asset 标 platform 或 runtime

```sh
x eget assetfit ip7z/7zip
```

quickjs-ng 含 .wasm (标 runtime/wasm)

```sh
x eget assetfit quickjs-ng/quickjs
```

flat array yml（跟 tsv 字段一致）

```sh
x eget assetfit --yml quickjs-ng/quickjs
```

envelope yml（eget/collectedAt + assets[]）

```sh
x eget assetfit --yml --verbose quickjs-ng/quickjs
```

## 使用

```sh
x eget assetfit [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-t`, `--tag` | 指定 release 版本标签 |
| `--pre-release` | 允许预发布版本（无 --tag 时生效） |
| `--verbose` | yml 走 envelope (eget/collectedAt + assets[]) 而非 flat array |
