---
url: /mod/dnf/cookbook-1.md
---

# x dnf - 增强你的 Fedora/CentOS 包管理体验

对于使用 Fedora 或 CentOS (以及其他基于 RPM 的发行版) 的用户来说，`dnf` 是日常必不可少的包管理工具。`x dnf` 命令在原生 `dnf` 的基础上，提供了一系列增强功能，旨在简化常见操作，提升效率和用户体验，特别是在网络环境不佳或需要频繁切换镜像源的场景下。

<Terminal demo="/mod/dnf.cn.json" size="large" />

## 交互式探索：轻松发现和安装软件包

厌倦了先 `dnf search` 再 `dnf install` 的流程？`x dnf` 提供了一个强大的交互式界面，让你在一个视图中完成软件包的搜索、查看信息和安装。

只需在终端输入：

```bash
x dnf
```

默认情况下，`x dnf` 会启动一个基于 `fzf` 的模糊搜索界面（如果你的系统安装了 `fzf`）。你可以直接输入关键词来筛选软件包列表。

::: tip
如果系统没有安装 `fzf`，`x dnf` 会自动降级到使用 `dmenu` 或其他备选方案。
:::

在这个界面中：

::::ul
:::li **实时搜索**: 输入字符即可实时过滤软件包列表。
:::
:::li **预览信息**: 选中一个软件包时，右侧窗口会显示 `dnf info` 的输出，让你快速了解包的详情。
:::
:::li **选择操作**: 按下回车键选中软件包后，会弹出菜单让你选择下一步操作：
   - **Install**: 安装选定的软件包。
   - **Reinstall**: 重新安装选定的软件包。
   - **Info**: 再次查看软件包的详细信息。
   - **Browse repo**: 在浏览器中打开该软件包在 Fedora Packages 网站上的页面。
   - **dnf --help**: 查看原生 dnf 的帮助。
   - **EXIT**: 退出。
:::
::::

这个交互式界面极大地简化了查找和安装新软件的过程，尤其是在你不确定确切包名的时候。

## 便捷的镜像源管理

在国内访问官方的 Fedora/CentOS 仓库有时速度不理想。更换为国内的镜像源是常见的优化手段。`x dnf` 让这个过程变得异常简单。

### 查看可用的镜像源

`x-cmd` 预设了一些常用的国内镜像源。你可以使用以下命令列出它们：

```bash
x dnf mirror ls
```

输出会类似这样：

```
Code       Url                                      Name
ali        https://mirrors.aliyun.com               阿里云镜像
huawei     https://mirrors.huaweicloud.com          华为云镜像
tuna       https://mirrors.tuna.tsinghua.edu.cn     清华大学镜像
ustc       https://mirrors.ustc.edu.cn              中国科学技术大学镜像
bfsu       https://mirrors.bfsu.edu.cn              北京外国语大学镜像
```

这里列出了镜像的代号 (Code)、URL 和名称。

### 一键切换镜像源

想要切换到阿里云镜像？只需执行：

```bash
x dnf mirror set ali
```

`x dnf` 会自动完成以下操作：

::::ol
:::li **备份**: 备份当前的 `/etc/yum.repos.d/fedora.repo` 和 `/etc/yum.repos.d/fedora-updates.repo` 文件（以防你需要恢复）。
:::
:::li **修改配置**: 修改仓库配置文件，注释掉 `metalink` 行，启用并修改 `baseurl` 指向阿里云镜像对应的地址。
:::
:::li **权限处理**: 如果当前用户没有直接修改配置文件的权限，`x dnf` 会提示并使用 `sudo` 来执行修改操作。
:::
:::li **刷新缓存**: 自动执行 `dnf clean all` 和 `dnf makecache --refresh` 来清除旧缓存并应用新的镜像源。
:::
::::

::: warning
切换镜像源会修改系统的仓库配置文件，请确保在进行操作前了解这些更改的影响。`x dnf` 会自动备份原有配置文件，如需恢复可以手动还原。
:::

同样，你可以将 `ali` 替换为 `tuna`、`huawei` 等其他 `x dnf mirror ls` 列出的代号来切换到相应的镜像源。

## 总结

`x dnf` 是原生 `dnf` 的一个强大助手，它通过提供交互式的软件包浏览器和极其简化的镜像源管理功能，显著提升了在 Fedora/CentOS 系统上进行包管理的效率和便捷性。无论是快速查找安装软件，还是优化下载速度，`x dnf` 都能为你节省大量时间和精力。现在就试试 `x dnf`，体验更流畅的包管理吧！
