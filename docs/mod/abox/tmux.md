---
url: /mod/abox/tmux.md
---
# x abox tmux

通过 tmux 连接到容器


::: tip 在容器中启动一个 tmux 会话，适合长时间运行的交互式任务。
如果不指定容器名称，默认连接名为 "abox-0" 的容器。
:::


## 例子

通过 tmux 连接到默认容器

```sh
x abox tmux
```

通过 tmux 连接到名为 mybox 的容器（简写）

```sh
x abox t mybox
```

通过 tmux 连接到名为 mybox 的容器中并启动名为 claude 的 tmux 会话

```sh
x abox t mybox:claude
```

## 使用

```sh
x abox tmux|t <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器名称（可选，默认为 abox-0） |
