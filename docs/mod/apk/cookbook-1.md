---
url: /mod/apk/cookbook-1.md
---

# x apk - Alpine Linux 软件包管理增强工具

Alpine Linux 以其轻量，安全而备受青睐，而 `apk` 作为其官方包管理器，同样简洁高效。但有时，我们希望有更友好的交互方式、更便捷的镜像切换以及更主动的安全防护。`x apk` 正是为此而生，它在原生 `apk` 的基础上，为你带来了全新的使用体验。

<Terminal demo="/cookbook/mod/apk.1.cn.json" size="large" />

## 交互式探索：像逛应用商店一样查找软件包

忘记那些需要精确记忆包名的日子吧！直接运行 `x apk`，你会进入一个交互式的软件包探索界面（默认使用强大的 `fzf` 工具）。在这里，你可以：

*   **模糊搜索:** 实时输入关键词，动态过滤软件包列表。
*   **实时预览:** 选中某个软件包，右侧窗口会立即显示其详细信息。
*   **便捷操作:** 选择心仪的软件包后，可直接选择安装或查看更详细的信息。

> 如果你没有安装 `fzf`，在你执行 `x apk` 命令后，`x-cmd` 会自动下载并启动 `fzf`，无需手动预装 `fzf`。

```sh
x apk
```

![x apk](/image/mod/apk.1_1.webp)

这种交互式的方式极大地降低了查找和安装软件包的门槛，尤其对于不确定具体包名的场景非常有用。

## 一键换源：告别龟速下载

在国内环境，直接连接 Alpine 官方源有时速度不理想。`x apk` 贴心地集成了镜像管理功能，让你轻松切换到速度更快的国内镜像。

想看看有哪些推荐的镜像源？

```sh
x apk mirror ls
```

执行该命令后，你会看到类似下面的列表，包含了官方源以及国内常用的镜像源，如阿里云、华为云、清华大学等。

```
Code          Url                                  Name
official      dl-cdn.alpinelinux.org               官方源
ali           mirrors.aliyun.com                   阿里云镜像
huawei        mirrors.huaweicloud.com              华为镜像
tuna          mirrors.tuna.tsinghua.edu.cn         清华大学镜像
ustc          mirrors.ustc.edu.cn                  中国科学技术大学镜像
sjtu          mirrors.sjtug.sjtu.edu.cn            上海交通大学镜像
```

找到心仪的镜像源后（比如清华大学的 `tuna`），只需一条命令即可完成切换：

```sh
x apk mirror set tuna
```

`x apk` 会自动备份原始配置，修改 `/etc/apk/repositories` 文件，并执行 `apk update` 更新索引。从此，享受飞一般的下载速度吧！如果想恢复到官方源，可以使用 `x apk mirror unset`。

## 安全扫描：主动防御，防患未然

软件供应链安全日益重要。你的系统里安装的软件包是否存在已知的安全漏洞？`x apk` 集成了 `osv-scanner`，让你能够方便地对已安装的软件包及其依赖进行漏洞扫描。

```sh
x apk osv
```

该命令会分析 `/lib/apk/db/installed` 文件，并将已安装的软件包列表提交给 OSV-Scanner 进行检测。扫描完成后，会报告发现的潜在漏洞信息，帮助你及时评估风险并采取相应措施（如升级软件包）。这对于维护系统安全至关重要。

::: tip
`x apk` 通过交互式界面、便捷的镜像管理和集成的安全扫描功能，极大地增强了 Alpine Linux 原生 `apk` 的使用体验。无论你是 Alpine 新手还是老用户，`x apk` 都能助你更高效、更安全地管理你的软件包。赶快尝试一下吧！
:::
