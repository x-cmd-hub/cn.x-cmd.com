---
url: /mod/termux.md
---
# x termux

全面的 Termux Android 实用工具。功能包括：
- 包管理（pkg 包装器）
- 系统属性查看（getprop 包装器）
- Termux:API 集成（短信、电池、音量等）
- PRoot 发行版管理（无需 root 运行 Linux 发行版）



注意：Termux:API 功能需要安装 Termux:API 应用和 termux-api 包。


::: tip 快捷命令：
- m = x termux（默认别名）
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## 例子

x-cmd 在 termux 环境中默认配置 m 为 x termux 的缩写, m 取自单词 machine 的第一个字母

```sh
m
```

安装 Ubuntu 发行版

```sh
x termux pd install ubuntu
```

在 Ubuntu 发行版中运行 bash

```sh
x termux prun ubuntu bash
```

读取并列出短信内容

```sh
x termux sms ls
```

发送短信。

```sh
x termux sms send -n <telephone number> <content>
```

朗读输入的文本内容

```sh
x termux say <read content>
```

让手机震动指定时长（单位毫秒，默认 200 毫秒

```sh
x termux vibrate <number>
```

x-cmd 在 termux 环境中默认配置 m 为 x termux 的缩写, m 取自单词 machine 的第一个字母

```sh
m
```

安装 Ubuntu 发行版

```sh
x termux pd install ubuntu
```

在 Ubuntu 发行版中运行 bash

```sh
x termux prun ubuntu bash
```

读取并列出短信内容

```sh
x termux sms ls
```

发送短信。

```sh
x termux sms send -n <telephone number> <content>
```

朗读输入的文本内容

```sh
x termux say <read content>
```

让手机震动指定时长（单位毫秒，默认 200 毫秒

```sh
x termux vibrate <number>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x termux pkg](/mod/termux/pkg.md) | Termux pkg 命令的增强版 |
| [x termux info](/mod/termux/info.md) | 输出 Termux 各项信息, 基于 termux-info 命令信息美化而成. |
| [x termux prop](/mod/termux/prop.md) | 输出 Termux 详细的的系统属性信息(近千项), 基于 getprop 命令信息美化而成. |
| [x termux vibrate](/mod/termux/vibrate.md) | 让手机震动指定时长（单位毫秒，默认 200 毫秒 |
| [x termux change-repo](/mod/termux/change-repo.md) | 更改 Termux 软件源镜像，以加快软件包下载速度或解决连接问题。 |
| [x termux say](/mod/termux/say.md) | 调用系统语音引擎朗读指定文本。 |
| [x termux battery](/mod/termux/battery.md) | 查看电池状态 |
| [x termux sms](/mod/termux/sms.md) | 手机短信管理. |
| [x termux vol](/mod/termux/vol.md) | 获取或设置 Android 设备的音量级别（如媒体音量、通话音量等）. |
| [x termux open](/mod/termux/open.md) | 打开文件或者网络链接, 注意, 只有当前在 Termux App, 才能打开文件管理器或者浏览器并显示相关资源. |
| [x termux browse](/mod/termux/browse.md) | 打开网络链接, 注意, 只有当前位于 Termux App 时, 才能打开浏览器并跳转到该网页. |
| [x termux prepare](/mod/termux/prepare.md) | 安装必要的包以更好地在 termux 中运行 x-cmd |
| [x termux proot](/mod/termux/proot.md) | 用户态模拟 chroot 环境，让非 root 用户在 Termux 中运行 Linux 发行版或隔离的文件系统。 |
| [x termux proot-distro](/mod/termux/proot-distro.md) | 基于 proot 的发行版管理工具，支持一键安装和启动 Ubuntu、Debian 等 Linux 发行版。 |
| [x termux alpine](/mod/termux/alpine.md) | Alpine Linux 发行版, 'x termux pd run alpine' 的快捷方式 |
| [x termux archlinux](/mod/termux/archlinux.md) | Arch Linux 发行版, 'x termux pd run archlinux' 的快捷方式 |
| [x termux debian](/mod/termux/debian.md) | Debian Linux 发行版, 'x termux pd run Debian' 的快捷方式 |
| [x termux fedora](/mod/termux/fedora.md) | Fedora Linux 发行版, 'x termux pd run fedora' 的快捷方式 |
| [x termux ubuntu](/mod/termux/ubuntu.md) | Ubuntu Linux 发行版, 'x termux pd run ubuntu' 的快捷方式 |
| [x termux suse](/mod/termux/suse.md) | SUSE Linux 发行版, 'x termux pd run suse' 的快捷方式 |
| [x termux prun](/mod/termux/prun.md) | 在指定的发行版中运行命令，等同于 `x termux pd run` |
