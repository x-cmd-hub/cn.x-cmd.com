---
url: /mod/termux/cookbook-2.md
---

# 用 Termux 构建便携式 Linux 开发环境
## Termux + PRoot：在移动设备上运行 Linux 子系统
借助 Termux 和 `proot-distro` 工具，用户可以在 Android 系统上运行多个主流 Linux 发行版（如 Ubuntu、Debian、Alpine 等），无需 root 权限即可获得一个相对完整的 Linux 环境。通过 PRoot 技术模拟 `chroot`，这些发行版运行在用户空间中，具有一定的隔离性和可移植性。

为降低操作复杂度，`x-cmd` 对安装、启动、管理流程进行了封装，用户可以通过更简单的命令快速完成 Linux 子系统的部署。

---
## 什么是 proot-distro？

`proot-distro` 是 Termux 推荐的 Linux 子系统管理工具，主要基于 **PRoot** 技术实现用户态的 Linux 容器环境，适用于不具备 root 权限的设备。

### 特性：
- **支持多种发行版**：如 Ubuntu、Debian、Fedora、Alpine 等
- **文件系统隔离**：各发行版拥有独立的根目录
- **基于用户空间运行**：不影响 Android 系统本身，无需修改系统分区
- **便于管理**：发行版数据全部位于 Termux 用户目录，可灵活迁移与清理

### x-cmd 增强 proot-distro 使用体验
`x-cmd` 提供了如 `m pd`（发行版管理）和 `m prun`（发行版运行）等封装命令，帮助用户更直观地操作 Linux 子系统。

- 一键安装或删除发行版
- 自动配置国内镜像源（如适用）
- 简化命令结构，统一命令体验

> 在 Termux 中，`x-cmd` 默认提供了 `m` 命令作为 `x termux` 的别名，便于快速调用。下文命令均以 `m` 作为前缀示例。

**示例：安装并运行 Ubuntu**
```bash
curl https://get.x-cmd.com | sh
m ubu  # 安装并启动 Ubuntu 子系统
```
**启动其他 linux 环境**
```bash
m alp   # 启动 Alpine
m fed   # 启动 Fedora
```

## 核心命令讲解：`m pd` 系列

`m pd` 是 `x termux pd` 的缩写，代表 proot-distro 的管理入口，支持查看、安装、删除发行版等功能：
1. 查看支持的 Linux 发行版列表。
```bash
m pd ls
```
2. 安装 Debian 子系统。
```bash
m pd install debian
```
3. 删除 Ubuntu 子系统（即清理掉下载的 rootfs 和环境配置）。
```bash
m pd remove ubuntu
```
> 你可以把它理解为“包管理器”，只是它管理的是完整的发行版，而不是单个软件包。

---
## proot-distro 中国区镜像加速

由于部分 proot-distro 镜像托管在 GitHub 等海外平台，在国内可能存在访问缓慢的问题。为此，x-cmd 做了以下的努力：
```bash
#  使用 `cnpatch` 子命令加速中国地区下载速度
m pd cnpatch
```
1. **镜像托管**：x-cmd 在 codeberg 上托管了 `proot-distro` 的镜像
2. **优化下载**：由于 proot-distro 没有提供换源的方案, 因此我们会在运行时复制 proot-distro 脚本, 并做一些改动, 使其可以从 **codeberg** 下载镜像, 并同时采用 `aria2` 来确保断点续传和下载质量.

---

## 文件访问：如何共享数据？
`proot-distro` 默认挂载了以下目录：
* `~/storage`：Termux 授权后的 Android 外部存储（如 Downloads、Pictures、DCIM 等）
* `~`：你的 Termux 主目录

所以你可以在发行版中直接操作手机文件。例如：
```bash
cd /data/data/com.termux/files/home/storage/downloads
ls
```
这样，你就能在 Ubuntu 中编辑你在手机上下载的文件，甚至用 `python` 处理照片、用 `ffmpeg` 转码视频、用 `awk` 处理日志数据……

## 总结：扩展 Termux 能力的实用工具链
结合 Termux 与 x-cmd 提供的封装命令，用户可以在 Android 设备上快速部署并运行多个 Linux 子系统，适用于移动开发、远程运维、学习测试等场景。整个过程不依赖 root 权限，配置流程简化，适合对终端环境有一定使用需求的用户。
