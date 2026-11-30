---
url: /mod/pkg.md
---
# x pkg

管理所有通过 x 安装的包，包括软件、插件和语言。支持搜索、安装部署、链接、环境变量引导启动和垃圾回收等操作。

## 例子

安装部署默认版本的 node

```sh
x pkg add node
```

列出 node 所有可供下载的版本

```sh
x pkg ls -a node
```

将 v20.11.1 版本的 node 的 shim 可执行文件软链接到 pkg 的公共 bin 目录，从而在全局环境中启用 node

```sh
x pkg link node v20.11.1
```

删除指定 pkg 包

```sh
x pkg gc node
```

更新 pkg 资源包信息

```sh
x pkg update
```

查看 node 默认版本的 sociality

```sh
x pkg sociality get node
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pkg try](/mod/pkg/try.md) | 将指定包设置在当前 shell 会话环境中尝试使用 |
| [x pkg untry](/mod/pkg/untry.md) | 取消当前 shell 会话环境中正在尝试使用的包 |
| [x pkg use](/mod/pkg/use.md) | 将指定包设置到全局环境使用 |
| [x pkg unuse](/mod/pkg/unuse.md) | 移除指定包已经 use link 的环境 |
| [x pkg upgrade](/mod/pkg/upgrade.md) | 升级全局环境中设置的指定包的版本，默认升级到 'default' 版本 |
| [x pkg add](/mod/pkg/add.md) | 安装部署指定 package |
| [x pkg sociality](/mod/pkg/sociality.md) | 设置指定 pkg 包的环境配置模式（sociality） |
| [x pkg link](/mod/pkg/link.md) | 将包的 shim 可执行文件软链接到 pkg 的公共 bin 目录（该目录已在全局 PATH 中），全局持久启用该包 |
| [x pkg path](/mod/pkg/path.md) | 将包的 bin 目录路径加入当前环境的 PATH，仅在当前 shell 会话中启用该包 |
| [x pkg boot](/mod/pkg/boot.md) | 为包设置必要的环境变量。例如 java 的 JAVA_HOME |
| [x pkg unboot](/mod/pkg/unboot.md) | 清除 pkg 模块为包设置的环境变量 |
| [x pkg gc](/mod/pkg/gc.md) | 尽量回收 pkg 包 |
| [x pkg update](/mod/pkg/update.md) | 更新所有 pkg 包的元数据配置文件 |
| [x pkg info](/mod/pkg/info.md) | 查看 pkg 包信息 |
| [x pkg which](/mod/pkg/which.md) | 查看 bin 文件路径 |
| [x pkg default_version](/mod/pkg/default_version.md) | 搜索应用默认版本 |
| [x pkg ls](/mod/pkg/ls.md) | 列出所有已下载软件 |
| [x pkg ll](/mod/pkg/ll.md) | 列出元数据中所有可用的包 |
| [x pkg xbin](/mod/pkg/xbin.md) | 为包生成包装函数并显示其 bin 文件路径 |
