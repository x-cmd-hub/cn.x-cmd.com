---
url: /mod/eget/upgrade.md
---
# x eget upgrade

把 use 装的 binary 刷新到最新 release（默认走 snap cache，重复 use 是不会自动升级的）


::: tip `x eget use <name>` 不会自动检查升级 —— 首次安装后，重复调用永远走 snap cache，0 网络。
想拿到最新版本必须显式调用 `x eget upgrade`。

裸 `x eget upgrade`（无参数、无 --all）会报错以避免误触 —— 要么指定名字，要么显式 --all。

`update` 是 `upgrade` 的别名（eget 没有 package index，二者语义无区别）。
:::


## 例子

预览所有可升级的 binary（不改文件）

```sh
x eget upgrade --dry-run --all
```

升级所有 use 装的 binary

```sh
x eget upgrade --all
```

只升级匹配名字或 owner/repo 的 binary

```sh
x eget upgrade fzf
```

## 使用

```sh
x eget upgrade [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 名字或 owner/repo（按 binname 精确匹配，否则按 owner/repo 子串匹配） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--all` | 升级 use 跟踪的所有 binary |
| `--dry-run` | 只打印 current→latest 对比，不下载、不替换文件 |
