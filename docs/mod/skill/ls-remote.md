---
url: /mod/skill/ls-remote.md
---
# x skill ls-remote

列出所有可用 skills（从远程仓库）


::: tip 数据源：x-cmd 模块（x-mod/*）、awesome skill 列表、GitHub 仓库（--github）。
数据每 7 天自动刷新，使用 'x skill update' 强制刷新。
:::


## 例子

示例: 以 TSV 格式列出所有 skills

```sh
x skill lr --tsv
```

示例: 从 GitHub 仓库列出 skills

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## 使用

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--csv` | 以 CSV 格式输出 |
| `--tsv` | 以 TSV 格式输出 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | 从 GitHub 仓库列出 skills |


### x skill ls-remote --github

从 GitHub 仓库列出 skills


- **使用**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | GitHub 仓库 URL |
