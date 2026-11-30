---
url: /mod/eget/usels.md
---
# x eget usels

列出所有 use 安装的记录（owner/repo 与 binary 名），TSV 格式带表头

## 例子

列出全部安装记录

```sh
x eget usels
```

统计安装条数（跳过表头）

```sh
x eget usels | tail -n +2 | wc -l
```

过滤特定仓库

```sh
x eget usels | grep ripgrep
```

## 使用

```sh
x eget usels
```