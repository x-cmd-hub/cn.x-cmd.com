---
url: /mod/aur.md
---
# x aur

x aur 是一个为 Arch Linux 用户设计的 AUR 辅助工具，结合 fzf 提供了一个流畅的交互式 UI，让用户可以直观地筛选和选择软件包。

此外，它还提供了查看热门软件包排行 (top) 和分析包受欢迎程度 (stat) 的功能，帮助用户快速定位 AUR 中高质量和流行的应用。

## 例子

使用 fzf 交互式搜索和查看软件包列表，等同于 'x aur fz'

```sh
x aur
```

查看 'x-cmd' 包的详细信息

```sh
x aur info x-cmd
```

查看 AUR 中最受欢迎的前 200 个应用

```sh
x aur top 200
```

以 TSV (制表符分隔值) 格式列出软件包列表

```sh
x aur ls --csv
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x aur fz](/mod/aur/fz.md) | 使用 fzf 交互式搜索和查看软件包列表 |
| [x aur info](/mod/aur/info.md) | 查看软件的详细信息 |
| [x aur ls](/mod/aur/ls.md) | 查看软件包列表 |
| [x aur top](/mod/aur/top.md) | 列出最受欢迎的软件包（默认显示 1000 个） |
| [x aur update](/mod/aur/update.md) | 更新 AUR 软件包列表 |
| [x aur stat](/mod/aur/stat.md) | 统计并展示 AUR 软件包受欢迎程度的区间分布，包括最受欢迎值和各区间内的包数量 |
