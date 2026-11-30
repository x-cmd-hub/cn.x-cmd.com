---
url: /mod/dnf.md
---
# x dnf

dnf 命令增强

## 例子

使用交互式 APP 搜索所有可用的软件包

```sh
x dnf
```

设置 dnf 的镜像源为阿里云镜像站

```sh
x dnf mirror set ali
```

列出当前可用的镜像源

```sh
x dnf mirror ls
```

使用 dnf 安装 curl

```sh
x dnf install curl
```

设置 dnf 使用的代理

```sh
x dnf proxy use http://127.0.0.0:8888
```
## 介绍



dnf 模块的目标是增强用户在命令行中使用 dnf 的体验，主要体现在以下几个方面：


1. 交互式 UI:
    - 提供系统支持安装软件包的交互式列表，以帮助用户更便捷地搜索软件包，减少输入错误。
    - 对于选中的软件包，用户可以选择安装、重新安装或查看信息等操作。
2. 更换镜像源: 使用 `dnf mirror` 命令可以快速更换适合的 dnf 镜像源，简化繁琐的配置过程，从而提高软件包的下载速度（目前仅支持 fedora 和 centos，未来将支持更多发行版）
3. 使用代理: 提供 proxy 命令，使用户更灵活地管理 dnf 的代理设置。
4. 对于需要 root 权限的命令，我们使用 sudo 模块进行了封装，省略了 sudo 前缀，确保所有命令格式统一为 `x dnf {subcmd}`。当然，非 root 用户在执行这些命令时仍需提供 sudo 密码。

## 使用

```sh
x dnf [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `dnf` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x dnf fz](/mod/dnf/fz.md) | 使用 fzf 作为交互式 UI 来选择需要安装的应用 |
| [x dnf install](/mod/dnf/install.md) | 通过 dnf 安装应用 |
| [x dnf mirror](/mod/dnf/mirror.md) | 设置 dnf 的镜像源 |
| [x dnf proxy](/mod/dnf/proxy.md) | 显示或更改 dnf 当前使用的代理 |
