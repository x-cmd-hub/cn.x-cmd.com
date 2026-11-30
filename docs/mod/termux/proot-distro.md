---
url: /mod/termux/proot-distro.md
---
# x termux proot-distro

基于 proot 的发行版管理工具，支持一键安装和启动 Ubuntu、Debian 等 Linux 发行版。

## 例子

查看支持的发行版

```sh
x termux pd ls
```

安装 Ubuntu 发行版

```sh
x termux pd install ubuntu
```

启动 Ubuntu 发行版

```sh
x termux pd run ubuntu
```

登录 Ubuntu 发行版

```sh
x termux pd login ubuntu
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x termux proot-distro cnpatch](#x-termux-proot-distro-cnpatch) | 我们将创建一个新的 proot-distro 代码库，这是对原 termux-proot-distro 的修改版本.

我们使用 aria2 替代 curl 确保可以断点续传(并发度控制为 2), 对于中国大陆用户, 部分 github 地址会自动转换为 Codeberg 地址.

因此用户不需要手动通过 mirror 设置镜像源.

由于下载会 proot-distro 会检测镜像的 hashsum, 以此来保障安全性.

这个命令仍处于实验阶段. |
| [x termux proot-distro install](#x-termux-proot-distro-install) | 安装指定的发行版。与 proot-distro 的 install 子命令类似，但如果用户执行 x termux patchcn 子命令, 将会执行新的 termux-proot-distro 来进行加速. |
| [x termux proot-distro run](#x-termux-proot-distro-run) | 在指定的发行版中运行命令。类似于 `x termux pg login`，但会自动下载并安装发行版.

后面会加入更多类似 docker run 的功能.

与 login 类似，创建 proot 容器需要一些时间，如果 Android 设备对 Termux App 有电源优化，可能会导致创建时间波动（我的设备从 2 秒到 10 秒不等，但关闭电源优化后稳定在 2 秒）。 |
| [x termux proot-distro prep](#x-termux-proot-distro-prep) | 准备 proot-distro 运行环境， 一般不需要手动调用.

实现是通过 pkg 来安装 proot 和 proot-distro, run 子命令内部会自动按需调用. |
| [x termux proot-distro help](#x-termux-proot-distro-help) | 显示帮助信息 |
| [x termux proot-distro backup](#x-termux-proot-distro-backup) | 备份指定的发行版 |
| [x termux proot-distro list](#x-termux-proot-distro-list) | 列出支持的发行版及其安装状态 |
| [x termux proot-distro login](#x-termux-proot-distro-login) | 启动指定发行版的登录 shell |
| [x termux proot-distro remove](#x-termux-proot-distro-remove) | 删除指定的发行版。警告：此命令会销毁数据！ |
| [x termux proot-distro rename](#x-termux-proot-distro-rename) | 重命名已安装的发行版。 |
| [x termux proot-distro reset](#x-termux-proot-distro-reset) | 从头重新安装指定发行版。警告：此命令会销毁数据！ |
| [x termux proot-distro restore](#x-termux-proot-distro-restore) | 恢复指定的发行版。警告：此命令会销毁数据！ |
| [x termux proot-distro clear-cache](#x-termux-proot-distro-clear-cache) | 清除已下载文件的缓存 |
| [x termux proot-distro copy](#x-termux-proot-distro-copy) | 从发行版复制文件或向其复制文件 |
| [x termux proot-distro rootfs](#x-termux-proot-distro-rootfs) | 打印存储发行版的根目录。 |
| [x termux proot-distro cd](#x-termux-proot-distro-cd) | 进入指定发行版的根目录。 |


### x termux proot-distro cnpatch

我们将创建一个新的 proot-distro 代码库，这是对原 termux-proot-distro 的修改版本.

我们使用 aria2 替代 curl 确保可以断点续传(并发度控制为 2), 对于中国大陆用户, 部分 github 地址会自动转换为 Codeberg 地址.

因此用户不需要手动通过 mirror 设置镜像源.

由于下载会 proot-distro 会检测镜像的 hashsum, 以此来保障安全性.

这个命令仍处于实验阶段.


- **使用**:

```sh
x termux proot-distro|pd cnpatch
```

### x termux proot-distro install

安装指定的发行版。与 proot-distro 的 install 子命令类似，但如果用户执行 x termux patchcn 子命令, 将会执行新的 termux-proot-distro 来进行加速.


- **使用**:

```sh
x termux proot-distro|pd install|i
```

### x termux proot-distro run

在指定的发行版中运行命令。类似于 `x termux pg login`，但会自动下载并安装发行版.

后面会加入更多类似 docker run 的功能.

与 login 类似，创建 proot 容器需要一些时间，如果 Android 设备对 Termux App 有电源优化，可能会导致创建时间波动（我的设备从 2 秒到 10 秒不等，但关闭电源优化后稳定在 2 秒）。


- **例子**:

在 Debian 发行版中运行 ls /bin

```sh
x termux pd run debian ls /bin
```

在 Alpine 发行版中运行 sh

```sh
x termux pd run alpine sh
```

- **使用**:

```sh
x termux proot-distro|pd run
```

### x termux proot-distro prep

准备 proot-distro 运行环境， 一般不需要手动调用.

实现是通过 pkg 来安装 proot 和 proot-distro, run 子命令内部会自动按需调用.


- **使用**:

```sh
x termux proot-distro|pd prep
```

### x termux proot-distro help

显示帮助信息


- **使用**:

```sh
x termux proot-distro|pd help
```

### x termux proot-distro backup

备份指定的发行版


- **使用**:

```sh
x termux proot-distro|pd backup
```

### x termux proot-distro list

列出支持的发行版及其安装状态


- **使用**:

```sh
x termux proot-distro|pd list|ls
```

### x termux proot-distro login

启动指定发行版的登录 shell


- **使用**:

```sh
x termux proot-distro|pd login|l
```

### x termux proot-distro remove

删除指定的发行版。警告：此命令会销毁数据！


- **使用**:

```sh
x termux proot-distro|pd remove|rm
```

### x termux proot-distro rename

重命名已安装的发行版。


- **使用**:

```sh
x termux proot-distro|pd rename
```

### x termux proot-distro reset

从头重新安装指定发行版。警告：此命令会销毁数据！


- **使用**:

```sh
x termux proot-distro|pd reset
```

### x termux proot-distro restore

恢复指定的发行版。警告：此命令会销毁数据！


- **使用**:

```sh
x termux proot-distro|pd restore
```

### x termux proot-distro clear-cache

清除已下载文件的缓存


- **使用**:

```sh
x termux proot-distro|pd clear-cache|clear
```

### x termux proot-distro copy

从发行版复制文件或向其复制文件


- **使用**:

```sh
x termux proot-distro|pd copy|cp
```

### x termux proot-distro rootfs

打印存储发行版的根目录。


- **使用**:

```sh
x termux proot-distro|pd rootfs
```

### x termux proot-distro cd

进入指定发行版的根目录。


- **使用**:

```sh
x termux proot-distro|pd cd
```