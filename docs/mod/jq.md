---
url: /mod/jq.md
---
# x jq

jq 是由 Stephen Dolan 于 2012 年开发的轻量级 JSON 处理工具。

`x jq` 是基于 jq 命令、为提升 jq 使用体验而设计的增强模块，具体的增强性改动如下：
1. 简化 jq 命令的安装：在确定当前环境中没有 jq 命令的情况下，`x jq` 会通过 x-cmd pkg 体系以一种不影响用户环境的方式下载安装 jq 。
2. 提供 `repl` 命令：它借助 fzf 为 jq 提供一种以交互模式读取和探索 JSON 数据的方法。

## 例子

Example: 从 JSON 文件中提取 name 字段

```sh
x jq '.name' data.json
```

Example: 遍历 JSON 数组中的每个元素

```sh
x jq '.items[]' data.json
```

Example: 启用交互模式处理 x ascii 的输出

```sh
x ascii --json | x jq r
```

Example: 启用交互模式处理 test.json

```sh
x jq r test.json
```

Example: 创建一个新的 JSON 对象

```sh
x jq -n '{"key":"value"}'
```

Example: 筛选 age 大于 18 的用户

```sh
x jq '.[] | select(.age > 18)' users.json
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x jq open](/mod/jq/open.md) | 用浏览器打开 jqplay.org 网站 |
| [x jq repl](/mod/jq/repl.md) | 使用交互式 JSON 查看器读取和探索 JSON 数据 |
| [x jq --cmd](/mod/jq/--cmd.md) | 直接运行 jq 命令 |
