---
url: /mod/neo.md
---
# x neo

Neofetch 是 screenfetch 的更新版本，其中 neo 意为 "new"。

X-CMD 将其理解为《黑客帝国》中的 Neo。提供的默认子命令

"fetch" 能够实现类似 neofetch 的功能。



从长远来说，neo 将发展成一个根据系统信息协助用户管理和

理解操作系统的 AI 智能体。后面我们将提供 "x neo chat"

以实现交互式的系统协助。



目前，它显示操作系统、内核、运行时间、软件包、Shell、

桌面环境、窗口管理器、CPU、GPU、内存等系统信息，

并配以发行版 ASCII 艺术 Logo。支持标准和大尺寸 ASCII 艺术 Logo、

多种显示模式（mini/std/all/llm/ui）以及可定制的信息组件。


::: tip 使用 'x neo logo ls' 查看所有支持的发行版 Logo
使用 'x neo logo large &lt;name&gt;' 显示大尺寸 Logo

使用 'x neo --cfg' 配置启动行为
:::


## 例子

使用默认设置显示系统信息

```sh
x neo
```

显示所有可用的系统信息

```sh
x neo fetch --all
```

列出所有支持的发行版 Logo

```sh
x neo logo ls
```

打印 Arch Linux ASCII 艺术 Logo

```sh
x neo logo print arch
```

打印大尺寸 Arch Linux Logo

```sh
x neo logo large arch
```

显示精简的系统信息

```sh
x neo fetch --mini
```

不显示 Logo，仅展示系统信息

```sh
x neo fetch --no-logo
```

配置启动行为

```sh
x neo --cfg
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x neo fetch](/mod/neo/fetch.md) | 显示系统信息（默认命令） |
| [x neo logo](/mod/neo/logo.md) | Logo 操作 - 打印 ASCII 艺术 Logo |
| [x neo update](/mod/neo/update.md) | 更新 neo 模块 |
| [x neo boot](/mod/neo/boot.md) | 启动操作，用于开机显示 |
| [x neo fastfetch](/mod/neo/fastfetch.md) | 运行 fastfetch 命令 |
| [x neo --cfg](/mod/neo/--cfg.md) | 配置 neo 设置（启动、tmux、ssh 模式） |
