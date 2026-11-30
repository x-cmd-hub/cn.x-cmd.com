---
url: /mod/slash/ls.md
---
# x slash ls

列出所有已注册的 slash command

## 例子

列出所有 slash command

```sh
x slash ls
```

以 TSV 格式输出

```sh
x slash ls --tsv
```

只输出命令名称

```sh
x slash ls --word
```

## 使用

```sh
x slash ls [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tsv` | 以 TSV 格式输出 |
| `--app` | 使用交互式应用界面 |
| `--word` | 只输出命令名称 |
| `--advise` | 以 name:desc 格式输出，用于命令补全 |
