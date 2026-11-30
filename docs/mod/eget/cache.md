---
url: /mod/eget/cache.md
---
# x eget cache

统一管理 eget 缓存（原始归档 + 抽取后的 snap binary）


::: tip eget 维护两套缓存：
- `cache/<owner>--<repo>/<version>/<asset>` —— 原始下载的归档包，带 SHA-256 校验。
  - `snap/<owner>--<repo>/<version>/bin/<binary>` —— 抽取后可直接执行的 binary。

`snap` / `use` / `upgrade` 全部走 snap 缓存；`download` 默认归档。
:::

::: tip `clear` 对两类缓存采用不同策略：归档每仓库保留 N 个版本（默认 5）；snap 只保留 `.default-version`（当前 active 版本），其它版本视为过期。
snap 默认版本被 `clear` 保护 —— 想彻底清掉需要 `rm <owner/repo>` 或 `purge`。
:::


## 例子

列出所有缓存条目（带 KIND / REPO / VERSION / BYTES 列）

```sh
x eget cache ls
```

显示三类缓存（归档 / snap / use 列表）的路径与占用

```sh
x eget cache info
```

清理：归档每仓库保留 5 个版本，snap 仅保留 .default-version

```sh
x eget cache clear 5
```

删除某仓库的归档 + snap 缓存

```sh
x eget cache rm jqlang/jq
```

用 URL 删除（与 owner/repo 等价）

```sh
x eget cache rm https://github.com/jqlang/jq
```

全部清空（不可恢复）

```sh
x eget cache purge
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x eget cache ls](#x-eget-cache-ls) | 列出 archive + snap 缓存条目（TSV：KIND / REPO / VERSION / BYTES / PATH） |
| [x eget cache info](#x-eget-cache-info) | 显示三类缓存的路径与大小 |
| [x eget cache clear](#x-eget-cache-clear) | 清理旧版本（归档每仓库保留 N 个，默认 5；snap 保留 .default-version） |
| [x eget cache purge](#x-eget-cache-purge) | 清空全部缓存（不可恢复） |
| [x eget cache rm](#x-eget-cache-rm) | 删除某仓库的归档 + snap 缓存 |


### x eget cache ls

列出 archive + snap 缓存条目（TSV：KIND / REPO / VERSION / BYTES / PATH）


- **例子**:

列出所有缓存条目

```sh
x eget cache ls
```

只看前面几条

```sh
x eget cache ls | head
```

- **使用**:

```sh
x eget cache ls
```

### x eget cache info

显示三类缓存的路径与大小


- **例子**:

显示 archive / snap / use 列表的路径与占用

```sh
x eget cache info
```

- **使用**:

```sh
x eget cache info
```

### x eget cache clear

清理旧版本（归档每仓库保留 N 个，默认 5；snap 保留 .default-version）


- **例子**:

清理：归档每仓库保留 5 个版本，snap 仅保留 .default-version

```sh
x eget cache clear 5
```

移除所有归档，snap 仅保留 .default-version

```sh
x eget cache clear 0
```

- **使用**:

```sh
x eget cache clear
```

### x eget cache purge

清空全部缓存（不可恢复）


- **例子**:

全部清空（不可恢复，下次 use/snap 会重新下载）

```sh
x eget cache purge
```

- **使用**:

```sh
x eget cache purge
```

### x eget cache rm

删除某仓库的归档 + snap 缓存


- **例子**:

用 owner/repo 删除

```sh
x eget cache rm jqlang/jq
```

用 URL 删除（与 owner/repo 等价）

```sh
x eget cache rm https://github.com/jqlang/jq
```

- **使用**:

```sh
x eget cache rm
```