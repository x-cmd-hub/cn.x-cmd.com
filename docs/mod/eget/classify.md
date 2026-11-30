---
url: /mod/eget/classify.md
---
# x eget classify

从 stdin 读 release JSON，给每个 asset 打 fit 标签（stdin-only 操作算子）


::: tip 跟 `x eget parse` 同源 —— 读 stdin 上的 release JSON，吐出每个 asset 的 fit label。
label 形式跟 `x eget assetfit` 一致：
  - `platform/<os>/<arch>` —— 单一平台
  - `platform/<os>/universal` —— 真正跨 arch 的 fat/universal binary
  - `runtime/<type>` 或 `runtime/<type>/<arch>` —— 包/解释器格式

`--json` / `--yml` 多带两个可选字段：`sha256`（来自 `<name>.sha256` 兄弟 asset）、`sig`（来自 `<name>.sig` / `.asc` / `.minisig`）。

`--tsv` 只 5 列（不带 sha256/sig），适合管道给 `awk` / `column`；需要验签或哈希完整性时用 `--json` / `--yml`。
:::

::: tip 走跟 `x eget assetfit` 完全相同的 awk 分类器（`lib/awk/share.awk` + `lib/awk/assetfit.awk`）—— 只是输入从 GitHub API 换成 stdin 上的 raw JSON。
因此 `x eget classify --json < release.json` 的输出 shape 跟 `x eget assetfit --json --yml`（剥 envelope 后）等价，是 TypeScript `lib/ts/AssetReport.ts` 端口的对齐目标。
:::


## 例子

给每个 asset 打 fit 标签（5 列 TSV：name / url / size / digest / fit）

```sh
< release.json x eget classify --tsv
```

链式调用：asset 给 JSON、classify 给 fit + sha256/sig

```sh
x eget asset BurntSushi/ripgrep --json | x eget classify --json
```

找所有 runtime 格式 asset（rpm/deb/whl/wasm 等）

```sh
< release.json x eget classify --yml | grep 'runtime/'
```

## 使用

```sh
x eget classify [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 每 asset 一对象：`{name, url, size, fit, sha256?, sig?}` |
| `--tsv` | 5 列 TSV：`name \t url \t size \t digest \t fit`（带表头） |
| `--yml` | 跟 --json 同 shape 的 flat array yml |
| `--tty` | stdout 是 tty 时的默认：5 列表格 |
| `--auto` | 根据 stdout 自动选 tty 或 tsv |
