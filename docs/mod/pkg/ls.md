---
url: /mod/pkg/ls.md
---
# x pkg ls

列出所有已下载软件

## 例子

列出已安装的包及其版本号

```sh
x pkg ls
```

列出 java 所有可供下载的版本

```sh
x pkg ls -a java
```

列出已下载的 node 版本

```sh
x pkg ls -i node
```

## 使用

```sh
x pkg ls [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-a`, `--all` |  | 列出可供下载的软件或版本 |
| `-d`, `--downloaded` |  | 列出所有已下载的候选项和版本 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-i`, `--installed` | 列出所有已安装的候选项和版本 |
