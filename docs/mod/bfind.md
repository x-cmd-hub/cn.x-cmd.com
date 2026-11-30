---
url: /mod/bfind.md
---
# x bfind

与 x find 共享剪枝规则的广度优先搜索，浅层优先，适合逐步深入探索目录结构


::: tip
与 x find 共享三维剪枝模型：(1) 隐藏目录，(2) 项目噪音，(3) HOME 平台目录。详见 x find --help。
:::

::: tip
默认搜索 3 层。用 --depth 加深。在 git 项目中优先使用 git ls-files 和 git grep。
:::


## 例子

BFS 搜索当前目录（默认3层）

```sh
x bfind .
```

5层搜索

```sh
x bfind --depth 5 .
```

显示全部结果

```sh
x bfind --all .
```

排除 vendor 和 target，查找 .go 文件

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

HOME 搜索，关闭 HOME 排除

```sh
x bfind --no-homeprune ~
```

三维全关，等同 raw find（BFS 模式）

```sh
x bfind --unhide-all --reset-prune --no-homeprune -- .
```

将 find 的 DFS 结果转为 BFS 顺序

```sh
find . -name "*.go" | x bfind --dfs2bfs
```

将 x find 的结果按深度重排

```sh
x find . -type f | x bfind --dfs2bfs
```

将 grep 匹配文件按浅层优先排列

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bfind --dfs2bfs](/mod/bfind/--dfs2bfs.md) | 将 stdin 的 DFS 路径重排为 BFS 顺序输出 |
