---
url: /mod/luarocks.md
---
# x luarocks

luarocks 的增强模块


::: tip
运行 `x luarocks help` 可以获取 luarocks 原生命令的 help
:::


## 例子

安装 lua-cjson 模块

```sh
x luarocks i lua-cjson
```

卸载 lua-cjson 模块

```sh
x luarocks remove lua-cjson
```

使用 luarocks.cn 服务器加速访问 https://luarocks.org 的速度

```sh
x luarocks install lua-cjson --server https://luarocks.cn
```
## 介绍



`x luarocks` 是 luarocks 命令的增强模块。该模块主要用于简化 luarocks 的安装配置，优化 luarocks 的使用体验。



## x luarocks 模块使用的 luarocks 版本



`x luarocks` 默认调用的是用户当前正在使用的 luarocks。如果用户的环境中没有 luarocks，`x luarocks` 模块将会安装并调用 [x-cmd pkg 体系提供的 luarocks](https://x-cmd.com/pkg/luarocks)，即 3.11.0 版本的 luarocks。



x-cmd pkg 体系提供的 luarocks 默认使用的是 x-cmd pkg 体系提供的 5.4.6 lua，用户可以调整 luarocks 的相应配置来选择使用其他版本的 lua。

在 **Windows 平台**上，x-cmd pkg 体系提供的 luarocks 为 LuaRocks 官方预编译的 luarocks;

在 **Linux 平台** 和 **MacOs 平台** 上，x-cmd pkg 体系是下载 LuaRocks 官方源码并使用 [cosmo 提供的 make](https://x-cmd.com/mod/cosmo) 来编译安装 luarocks。



## 对 luarocks instll 功能依赖 gcc、unzip 等工具的处理



`x luarocks install` 默认调用的是用户当前正在使用的 gcc、unzip 等工具。如果用户的环境中没有，我们提供 `x lua ensurecc` + `x cosmo use unzip` 作为备用方案，该方案无需 **root 权限** 即可帮用户快速搭建好环境，并且该方案能在 **Windows 平台**、**Linux 平台** 和 **MacOs 平台** 上。

有关 `x lua ensurecc` 和 `x cosmo use unzip` 的详细信息请移步到 [x-cmd mod](https://x-cmd.com/mod/)查看。

## 使用

```sh
x luarocks [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `luarocks` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | 在浏览器上查看 luarocks 或 Lua 模块的信息 |
| [x luarocks install](#x-luarocks-install) | 安装 Lua 模块 |
| [x luarocks proxy](#x-luarocks-proxy) | 显示或更改 luarocks 当前使用的代理 |
| [x luarocks admin](#x-luarocks-admin) | 使用 luarocks-admin 管理 LuaRocks 存储库 |
| [x luarocks help](#x-luarocks-help) | 显示命令的帮助信息。 |
| [x luarocks completion](#x-luarocks-completion) | 输出一个 shell 自动补全脚本。 |
| [x luarocks build](#x-luarocks-build) | 构建/编译一个 rock。 |
| [x luarocks config](#x-luarocks-config) | 查询 LuaRocks 配置的信息。 |
| [x luarocks doc](#x-luarocks-doc) | 显示已安装 rock 的文档。 |
| [x luarocks download](#x-luarocks-download) | 从 rocks 服务器下载特定的 rock 文件。 |
| [x luarocks init](#x-luarocks-init) | 使用 LuaRocks 初始化 Lua 项目的目录。 |
| [x luarocks lint](#x-luarocks-lint) | 检查 rockspec 的语法。 |
| [x luarocks list](#x-luarocks-list) | 列出当前已安装的 rock。 |
| [x luarocks make](#x-luarocks-make) | 使用 rockspec 编译当前目录中的包。 |
| [x luarocks new_version](#x-luarocks-new-version) | 为 rock 的新版本自动生成一个 rockspec。 |
| [x luarocks pack](#x-luarocks-pack) | 创建一个 rock，打包源码或二进制文件。 |
| [x luarocks path](#x-luarocks-path) | 返回当前配置的包路径。 |
| [x luarocks purge](#x-luarocks-purge) | 从树中删除所有已安装的 rock。 |
| [x luarocks remove](#x-luarocks-remove) | 卸载一个 rock。 |
| [x luarocks search](#x-luarocks-search) | 查询 LuaRocks 服务器。 |
| [x luarocks show](#x-luarocks-show) | 显示已安装 rock 的信息。 |
| [x luarocks test](#x-luarocks-test) | 运行当前目录中的测试套件。 |
| [x luarocks unpack](#x-luarocks-unpack) | 解包一个 rock 的内容。 |
| [x luarocks upload](#x-luarocks-upload) | 将 rockspec 上传到公共 rocks 存储库。 |
| [x luarocks which](#x-luarocks-which) | 告诉给定模块名称对应的文件。 |
| [x luarocks write_rockspec](#x-luarocks-write-rockspec) | 为 rockspec 文件编写模板。 |


### x luarocks open

在浏览器上查看 luarocks 或 Lua 模块的信息


- **使用**:

```sh
x luarocks open [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--home` | 查看 luarocks 的官方主页 |
| `--gh` | 查看 luarocks 的 github 仓库 |
| `--search` | 在 luarocks 中搜索 Lua 模块 |


### x luarocks install

安装 Lua 模块


- **使用**:

```sh
x luarocks install|i <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Lua 模块 |


### x luarocks proxy

显示或更改 luarocks 当前使用的代理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | 列出 luarocks 使用的代理 |
| [x luarocks proxy use](#x-luarocks-proxy-use) | 设置 luarocks 使用的代理 |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | 取消设置 luarocks 使用的代理 |
| [x luarocks proxy try](#x-luarocks-proxy-try) | 设置仅对当前 Shell 有效的代理 |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | 取消设置仅对当前 Shell 有效的代理 |


### x luarocks proxy ls

列出 luarocks 使用的代理


- **使用**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

设置 luarocks 使用的代理


- **使用**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

取消设置 luarocks 使用的代理


- **使用**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

取消设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

使用 luarocks-admin 管理 LuaRocks 存储库


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | 显示命令的帮助信息。 |
| [x luarocks admin completion](#x-luarocks-admin-completion) | 输出一个 shell 自动补全脚本。 |
| [x luarocks admin add](#x-luarocks-admin-add) | 将 rock 或 rockspec 添加到 rocks 服务器。 |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | 为存储库编译清单文件。 |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | 刷新远程 rocks 服务器的本地缓存。 |
| [x luarocks admin remove](#x-luarocks-admin-remove) | 从 rocks 服务器中删除 rock 或 rockspec。 |


### x luarocks admin help

显示命令的帮助信息。


- **使用**:

```sh
x luarocks admin help
```

### x luarocks admin completion

输出一个 shell 自动补全脚本。


- **使用**:

```sh
x luarocks admin completion
```

### x luarocks admin add

将 rock 或 rockspec 添加到 rocks 服务器。


- **使用**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

为存储库编译清单文件。


- **使用**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

刷新远程 rocks 服务器的本地缓存。


- **使用**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

从 rocks 服务器中删除 rock 或 rockspec。


- **使用**:

```sh
x luarocks admin remove
```

### x luarocks help

显示命令的帮助信息。


- **使用**:

```sh
x luarocks help
```

### x luarocks completion

输出一个 shell 自动补全脚本。


- **使用**:

```sh
x luarocks completion
```

### x luarocks build

构建/编译一个 rock。


- **使用**:

```sh
x luarocks build
```

### x luarocks config

查询 LuaRocks 配置的信息。


- **使用**:

```sh
x luarocks config
```

### x luarocks doc

显示已安装 rock 的文档。


- **使用**:

```sh
x luarocks doc
```

### x luarocks download

从 rocks 服务器下载特定的 rock 文件。


- **使用**:

```sh
x luarocks download
```

### x luarocks init

使用 LuaRocks 初始化 Lua 项目的目录。


- **使用**:

```sh
x luarocks init
```

### x luarocks lint

检查 rockspec 的语法。


- **使用**:

```sh
x luarocks lint
```

### x luarocks list

列出当前已安装的 rock。


- **使用**:

```sh
x luarocks list
```

### x luarocks make

使用 rockspec 编译当前目录中的包。


- **使用**:

```sh
x luarocks make
```

### x luarocks new_version

为 rock 的新版本自动生成一个 rockspec。


- **使用**:

```sh
x luarocks new_version
```

### x luarocks pack

创建一个 rock，打包源码或二进制文件。


- **使用**:

```sh
x luarocks pack
```

### x luarocks path

返回当前配置的包路径。


- **使用**:

```sh
x luarocks path
```

### x luarocks purge

从树中删除所有已安装的 rock。


- **使用**:

```sh
x luarocks purge
```

### x luarocks remove

卸载一个 rock。


- **使用**:

```sh
x luarocks remove
```

### x luarocks search

查询 LuaRocks 服务器。


- **使用**:

```sh
x luarocks search
```

### x luarocks show

显示已安装 rock 的信息。


- **使用**:

```sh
x luarocks show
```

### x luarocks test

运行当前目录中的测试套件。


- **使用**:

```sh
x luarocks test
```

### x luarocks unpack

解包一个 rock 的内容。


- **使用**:

```sh
x luarocks unpack
```

### x luarocks upload

将 rockspec 上传到公共 rocks 存储库。


- **使用**:

```sh
x luarocks upload
```

### x luarocks which

告诉给定模块名称对应的文件。


- **使用**:

```sh
x luarocks which
```

### x luarocks write_rockspec

为 rockspec 文件编写模板。


- **使用**:

```sh
x luarocks write_rockspec
```