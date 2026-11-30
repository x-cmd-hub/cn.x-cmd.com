---
url: /mod/eget/ls.md
---
# x eget ls

不带参数时，列出 x install 数据库中所有可用 eget 安装的包；带参数时，列出仓库的 release 版本或指定版本的 artifact


::: tip 无参数调用 `x eget ls` 会从 `x install --ls --tsv` 中筛选 rule 列含 `/eget` 的条目，输出 NAME / REPO / DESCRIPTION 三列 TSV。
数据量较大（约 800+ 行），适合管道处理：`x eget ls | grep ripgrep`、`x eget ls | head`、`x eget ls | fzf`。
:::


## 例子

列出所有可用 eget 安装的包（来自 x install）

```sh
x eget ls
```

过滤特定关键词

```sh
x eget ls | grep ripgrep
```

列出仓库的所有 release 版本

```sh
x eget ls BurntSushi/ripgrep
```

列出指定 release 的 artifact

```sh
x eget ls BurntSushi/ripgrep 14.1.0
```

列出 GitLab 仓库的 release

```sh
x eget ls gl:owner/repo
```

## 使用

```sh
x eget ls [FLAGS] <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库（user/repo 或 gh:/gl:/cb: 短名） |
| `#2` | 指定版本标签（省略则列出所有版本） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--forge` | 指定平台 |
| `--limit` | 最大列出版本数（默认 20） |
| `--no-ccmd` | 跳过缓存，强制重新请求 API |
