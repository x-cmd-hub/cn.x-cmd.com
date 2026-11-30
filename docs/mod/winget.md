---
url: /mod/winget.md
---
# x winget

在 WSL2 或 Git Bash 终端中通过命令行调用 winget 安装程序，实现 Windows 软件包的快速安装、更新和管理

## 例子

列出所有已安装的软件

```sh
x winget ls
```

使用 winget 安装 7zip

```sh
x winget install 7zip
```

将镜像源设置为中国国内镜像源

```sh
x winget mirror set ustc
```

设置代理服务器的参数为 127.0.0.1:8080

```sh
x winget proxy use 127.0.0.1:8080
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x winget mirror](/mod/winget/mirror.md) | 管理 winget 的镜像源 |
| [x winget install](/mod/winget/install.md) | 安装指定的应用程序 |
| [x winget proxy](/mod/winget/proxy.md) | 显示或更改 winget 当前使用的代理 |
| [x winget ls](/mod/winget/ls.md) | 列出已安装软件 |
| [x winget la](/mod/winget/la.md) | 列出可安装的软件 |
| [x winget ddgo](/mod/winget/ddgo.md) | 使用 DuckDuckGo 在 learn.microsoft.com 和 github.com/microsoft/winget-pkgs 搜索相关的信息 |
| [x winget ddgoai](/mod/winget/ddgoai.md) | 使用 DuckDuckGo 和 AI 模块在 learn.microsoft.com 和 github.com/microsoft/winget-pkgs 总结筛选相关的信息 |
| [x winget --](/mod/winget/--.md) | 执行 winget 原生命令 |
