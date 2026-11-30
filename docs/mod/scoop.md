---
url: /mod/scoop.md
---
# x scoop

基于 scoop 的增强模块，提供自动下载、高效搜索、镜像加速和命令补全等功能，实现与 shell 的无缝集成

## 例子

列出已安装的软件

```sh
x scoop ls/list
```

启用 aria2，使用多线程下载软件包

```sh
x scoop aria2 enable
```

查看 Telegram 的详细信息

```sh
x scoop info telegram --verbose
```

不使用本地缓存，从远程源重新下载最新的 telegram

```sh
x scoop install telegram --no-cache
```

查看当前使可用的 bucket

```sh
x scoop bucket list
```

添加已知 bucket

```sh
x scoop bucket add <bucket>
```

添加第三方 bucket

```sh
x scoop bucket add <name> <repo>
```

使用第三方 bucket 下载

```sh
x scoop install <bucket name>/<app_name>
```

使用原生代理命令

```sh
x scoop config proxy 127.0.0.0:8888
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x scoop qs](/mod/scoop/qs.md) | 使用 scoop-search 快速搜索可用的应用程序 |
| [x scoop aria2](/mod/scoop/aria2.md) | 启用/禁用 aria2 |
| [x scoop config](/mod/scoop/config.md) | 获取或设置配置值 |
| [x scoop proxy](/mod/scoop/proxy.md) | 通过 x-cmd proxy 模块使用代理 |
| [x scoop mirror](/mod/scoop/mirror.md) | 显示或更改 Scoop 当前使用的镜像 |
| [x scoop ls](/mod/scoop/ls.md) | 列出已安装的应用程序 |
| [x scoop la](/mod/scoop/la.md) | 列出所有可安装的软件 |
| [x scoop ddgo](/mod/scoop/ddgo.md) | 使用 DuckDuckGo 在 github.com/ScoopInstaller 搜索相关的信息 |
| [x scoop ddgoai](/mod/scoop/ddgoai.md) | 使用 DuckDuckGo 和 AI 模块在 github.com/ScoopInstaller 总结筛选相关的信息 |
| [x scoop --](/mod/scoop/--.md) | 执行 scoop 原生命令 |
