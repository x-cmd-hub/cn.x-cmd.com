---
url: /mod/ps/tree.md
---
# x ps tree

使用 BFS 遍历显示进程树。

支持多种输出格式，并可根据 stdout 自动检测。

## 例子

Example: 显示 PID 1 的进程树（默认 TSV 输出）

```sh
x ps tree 1
```

Example: 以 CSV 格式输出

```sh
x ps tree 1 --csv
```

Example: 仅输出子进程 PID 列表

```sh
x ps tree 1 --pidlist
```

Example: 反向输出（从叶子到根）

```sh
x ps tree 1 --reverse
```

Example: 使用交互式 UI 查看

```sh
x ps tree 1 --app
```

## 使用

```sh
x ps tree <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 树遍历的根 PID（默认：1） |
