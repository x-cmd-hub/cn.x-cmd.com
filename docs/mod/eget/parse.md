---
url: /mod/eget/parse.md
---
# x eget parse

从 stdin 读 raw release JSON，吐出 per-asset 行（stdin-only 操作算子）


::: tip 纯管道操作算子：读 stdin 上的 release JSON（GitHub / GitLab / Codeberg 都行），不做任何 API 请求。
输入可来自 `x eget asset --json`、`x eget lsasset --json`、或 `curl .../releases/<tag>`。

三个 shape：
  - `--tsv`  →  `name\turl\tsize\tdigest` 四列（表头 + 每 asset 一行）
  - `--json` →  原 release 对象直传（剥掉 release-report envelope），给 `x eget classify` 或 jq 进一步处理
  - `--yml`  →  `{release-report: {collectedAt, release: ...}}` envelope，给 stat 工具聚合

默认 `auto`：stdout 是 tty 时走 `--tty`（带 header 表格），否则 `--tsv`。
:::

::: tip
和 `x eget classify` 是一对基本算子 —— `parse` 抽 shape、`classify` 打 label，组合覆盖所有需要 release JSON 的下游场景。
:::


## 例子

把 asset JSON 抽成 4 列 TSV

```sh
x eget asset BurntSushi/ripgrep --json | x eget parse --tsv
```

curl raw release + jq 抽文件名（中间 parse 把 envelope 剥掉）

```sh
curl -sL https://api.github.com/repos/jqlang/jq/releases/latest | x eget parse --json | jq '.assets[].name'
```

yml envelope 输出（带 collectedAt），给 stat 工具聚合用

```sh
< release.json x eget parse --yml
```

## 使用

```sh
x eget parse [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 输出原 release 对象（剥掉 envelope）作为单行 JSON |
| `--tsv` | 输出 4 列 TSV：`name \t url \t size \t digest`（带表头） |
| `--yml` | 输出 `{release-report: {collectedAt, release}}` envelope 的 yml |
| `--tty` | stdout 是 tty 时的默认：4 列带 header 表格 |
| `--auto` | 根据 stdout 自动选 tty 或 tsv |
