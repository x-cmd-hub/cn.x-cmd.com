---
url: /mod/yq.md
---
# x yq

yq (YAML Query) 是一个轻量级的 YAML、JSON、XML 处理器，主要用于查询和提取 YAML 数据。

`x yq` 是基于 yq 命令、为提升 yq 使用体验而设计的增强模块，具体的增强性改动如下：
1. 简化 yq 命令的安装：在确定当前环境中没有 yq 命令的情况下，`x yq` 会通过 x-cmd pkg 体系以一种不影响用户环境的方式下载安装 yq 。
2. 提供 `repl` 命令：它借助 fzf 为 yq 提供一种以交互模式读取和探索 YAML 数据的方法。

## 例子

启用交互模式处理 `x ascii --yml` 命令的结果

```sh
x ascii --yml | x yq r
```

启用交互模式处理 test.yml

```sh
x yq r test.yml
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x yq repl](/mod/yq/repl.md) | 使用交互式 YAML 查看器读取和探索 YAML 数据 |
| [x yq --cmd](/mod/yq/--cmd.md) | 直接运行 yq 命令 |
