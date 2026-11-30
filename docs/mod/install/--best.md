---
url: /mod/install/--best.md
---
# x install --best

根据优先级自动选择最佳安装方法

## 例子

自动选择最佳方式安装 bun

```sh
x install --best bun
```

打印安装 bun 的最佳命令但不执行

```sh
x install --best --printcmd bun
```

优先使用 brew 安装 bun，其次 xpkg

```sh
x install --best --priority brew,xpkg bun
```

使用最佳方式批量安装

```sh
x install --best bun vim
```

## 使用

```sh
x install --best [OPTIONS] [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要安装的软件名 |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-p`, `--priority` |  | 逗号分隔的工具优先级列表（如 brew,apt,uv） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--printcmd`, `--dry-run` | 打印最佳安装命令但不执行 |
