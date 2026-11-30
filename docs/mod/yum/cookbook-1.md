---
url: /mod/yum/cookbook-1.md
---

<Terminal demo="/mod/yum.cn.json" size="large" />

# x yum - yum 命令增强

`yum` 是 CentOS、Fedora 和 RHEL 等 Linux 发行版上广泛使用的软件包管理器。`x-cmd` 的 `yum` 模块对原生 `yum` 命令进行了增强，提供了更友好的交互界面、镜像源切换、代理设置等功能，让包管理更加便捷高效。无论您是 Linux 新手还是经验丰富的系统管理员，`x yum` 都能让您的包管理工作事半功倍。

## 核心特性

::::ul
:::li 交互式软件包安装 (x yum)
告别繁琐的命令行输入！x yum 提供了一个直观的交互式列表，您可以轻松浏览、搜索可用的软件包。选中软件包后，您可以选择安装 (install)、重新安装 (reinstall)、查看信息 (info) 或浏览软件仓库。这种交互方式大大降低了新手用户的学习门槛，也提高了高级用户的操作效率
:::

:::li 快速镜像源切换 (x yum mirror)
x yum mirror 让您轻松切换到国内镜像源（如阿里云、中国科学技术大学、清华大学等），大幅提升软件包下载速度
- `x yum mirror ls`: 列出所有可用的镜像源，并清晰地展示它们的名称、URL 和代码
- `x yum mirror current`: 查看当前使用的镜像源，方便您了解当前的配置
- `x yum mirror set <镜像源代码>`: 切换到指定的镜像源 (例如 x yum mirror set ali)
- `x yum mirror unset`: 恢复到官方默认源，确保您在需要时可以回退到原始设置
:::

:::li 灵活的代理设置 (x yum proxy)
x yum proxy 帮助您轻松管理 yum 的代理设置，无论您是在企业内网还是需要通过代理访问外部资源，都能轻松应对
- `x yum proxy use <代理地址>`: 设置全局代理，让所有 yum 操作都通过指定的代理进行
- `x yum proxy unuse`: 取消全局代理设置，恢复直接连接
- `x yum proxy try <代理地址>`: 设置仅对当前 shell 会话有效的临时代理，方便您在测试或临时需求时使用
- `x yum proxy untry`: 取消临时代理，回到之前的网络配置
- `x yum proxy run <命令>`: 在代理环境下运行指定的命令，确保命令能够通过代理正常执行
:::

:::li 无缝集成原生 Yum 命令
x yum 完全兼容原生 yum 的所有命令和选项，您无需改变原有的使用习惯。对于需要 root 权限的命令（如 install, remove 等），x yum 会自动使用 sudo，您只需输入密码即可，无需手动切换用户或添加 sudo 前缀
:::
::::

## 安装和配置

要使用 x-cmd 的 yum 模块，您需要先安装 x-cmd。请参考 x-cmd 的官方文档获取安装指南。安装完成后，x yum 即可直接使用，无需额外配置。

## 详细用法示例

1. **交互式安装软件包**:

    ```bash
    x yum
    ```

    这将打开一个交互式列表。您可以使用上下箭头键浏览，输入关键字搜索，然后按回车键选中软件包。接下来，您可以选择安装、重新安装、查看信息等操作。

2. **切换到阿里云镜像**:

    ```bash
    x yum mirror set ali
    ```

    这将把您的 yum 镜像源切换到阿里云，加快软件包下载速度。

3. **查看当前镜像源**:

    ```bash
    x yum mirror current
    ```
    可以查看当前yum使用的具体镜像源配置

4. **设置全局代理**:

    ```bash
    x yum proxy use http://127.0.0.1:8234
    ```

    将所有 yum 流量通过 http://127.0.0.1:8234 代理。

5. **安装 curl 软件包**:

    ```bash
    x yum install curl
    ```

    这与原生的 sudo yum install curl 效果相同，但更简洁。

6. **查看 yum 的帮助信息**:

    ```bash
    x yum --help
    ```
    或者
    ```bash
    x yum -h
    ```

## 常见问题解答

::::ul
:::li 为什么有些命令需要输入密码？
因为 yum 的某些操作（如安装、删除软件包）需要 root 权限。x yum 内部使用 sudo 来执行这些命令，所以需要您输入密码
:::

:::li x yum mirror 支持哪些发行版？
目前，x yum mirror 主要支持 CentOS、Fedora 和 RHEL。未来计划支持更多发行版
:::

:::li 如何更新 x-cmd 和 yum 模块？
x-cmd 通常会提供自身的更新机制。请参考 x-cmd 的文档了解如何更新
:::
::::

## 总结

x-cmd 的 yum 模块通过提供交互式界面、镜像源切换、代理设置等功能，显著提升了 yum 的易用性和便捷性。无论您是 Linux 新手还是经验丰富的系统管理员，x yum 都能让您的包管理工作更加轻松高效。希望这份指南能帮助您快速上手 x yum，享受更愉快的命令行体验！
