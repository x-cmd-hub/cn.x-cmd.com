---
url: /mod/top.md
---
# x top

使用增强的交互式 UI 显示实时进程信息。

当可用时自动使用 bottom (btm) 以获得更好的可视化效果。

在非 TTY 环境中回退到系统 top 命令。


::: tip 交互模式下会自动下载 bottom，若想卸载可以使用 'x env gc bottom' 命令。
关于 bottom，请访问 https://x-cmd.com/pkg/bottom
:::


## 例子

示例: 使用 bottom 启动交互式进程查看器

```sh
x top
```

示例: 显式启动 bottom 进程查看器

```sh
x top btm
```

示例: 直接运行系统 top 命令

```sh
x top --
```

示例: 以基础模式启动 bottom

```sh
x top btm --basic
```

示例: 检测输出是否被管道传输，回退到系统 top

```sh
echo test | x top
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x top btm](/mod/top/btm.md) | 启动 bottom 进程查看器 |
| [x top --](/mod/top/--.md) | 直接运行系统 top 命令 |
