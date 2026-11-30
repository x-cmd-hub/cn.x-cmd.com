---
url: /mod/eget/use.md
---
# x eget use

安装 binary 到 ~/.local/bin


::: tip
无需先 snap，use 会自动下载并安装。如果已有 snap 缓存则直接使用。
:::


## 例子

用裸名安装（自动反查 jqlang/jq）

```sh
x eget use jq
```

用 owner/repo 安装

```sh
x eget use BurntSushi/ripgrep
```

安装指定版本

```sh
x eget use --tag 0.55.0 junegunn/fzf
```

安装到指定目录

```sh
x eget use --to /usr/local/bin cli/cli
```

覆盖已存在的同名 binary

```sh
x eget use --force fzf
```

## 使用

```sh
x eget use [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--to` |  | 目标目录（默认 ~/.local/bin） |
| `-t`, `--tag` |  | 指定 release 版本标签 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--force` | 覆盖已存在的文件 |
