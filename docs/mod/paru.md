---
url: /mod/paru.md
---
# x paru

`x paru` 是一个为 Arch Linux 用户设计的 `paru` AUR 助手增强工具。它通过集成 `fzf` 这一强大的交互式模糊搜索工具，极大地简化了软件包的查找、选择和安装流程。

将 `paru` 的常用功能封装成更直观的子命令，如 `ls`（列出已安装的包）和 `info`（查看包的详细信息），从而为用户提供一个更高效、更友好的包管理体验。

## 例子

使用 fzf 作为交互式 UI 来选择需要安装的应用

```sh
x paru fz
```

查看 'x-cmd' 包的详细信息

```sh
x paru info x-cmd
```

查看软件包列表

```sh
x paru ls
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x paru fz](/mod/paru/fz.md) | 使用 fzf 作为交互式 UI 来选择需要安装的应用 |
| [x paru ls](/mod/paru/ls.md) | 查看软件包列表 |
| [x paru info](/mod/paru/info.md) | 查看软件的详细信息 |
