---
url: /start/dependency.md
---

# 运行依赖

`x-cmd` 设计之初便秉持**最小化依赖**的理念，确保用户无需额外安装繁杂的组件，即可在各类系统环境中顺畅安装运行。

## 核心依赖系统预装工具

x-cmd 的运行依赖于系统自带的基础工具（如 ls、cat、mkdir、find、curl、awk）；而对于其他功能扩展性工具（如 `7za`、`yq`、`fzf`），x-cmd 会在首次使用时在当前环境寻找, 如果找不到, 将从 x-cmd 的 pkg 官方源 ( 少数采用 pixi 方案则从 conda 官方源下载 )，无需用户手动预装。

::::ul
:::li `curl`/`wget`
x-cmd 的网络请求功能主要依赖于 `curl`。如果环境中没有 curl，x-cmd 会自动使用 `wget` 下载 curl。
:::
:::li `awk`
x-cmd 的文本处理功能大量依赖了 awk。
:::
::::

## 关于 AWK

在不同环境下的 `awk` 版本可能存在差异，如正则表达式、UTF-8 的支持、流式处理的缓存策略等，我们尽最大的努力优化了兼容性。如遇异常，欢迎提交 [issue](https://github.com/x-cmd/x-cmd/issues)。

:::tip 为了方便复原和定位问题，请在 issue 中提供**报错日志/截图**、**系统环境**、**AWK 版本**等相关信息。
:::

### 常见 AWK 实现

| awk | 系统 | 版本 |
| --- | --- | --- |
| mawk | debian 系/ubuntu 系 | 1.3.3/1.3.4 |
| nawk | macos | macos 11 (Big Sur，2020年发布) 及以后系统所预装的 nawk 版本 |
| busybox-awk | alpine | |
| gawk | arch/redhat/fedora 等系统 | |

### MacOS 与 nawk

**x-cmd 内的 awk 库以文件为单位组织**，而 MacOS 10 (Catalina) 所自带的 awk 是一个版本较旧的 nawk，该版本不接受多个 `-f <awk-filepath>` 参数。在该环境下使用 x-cmd，会出现报错：`/usr/bin/awk: too many -f options`。

:::warning 为什么不对旧版 nawk 做兼容？
2022 年设计 awk 模块时，实验过几种替代方案（如运行时生成合并 awk 文件），但弊处明显:
1. 运行时增加临时文件，带来额外的文件系统开销和管理成本
2. 每次启动需要检测依赖文件是否更新，带来启动开销
3. 同一用户下会有多个 x-cmd 版本，增加生成文件的管理成本

考虑到不支持该项特性的 awk 只会越来越少，因此决定放弃对该 nawk 版本的支持。
:::

**解决方案**：

::::ol
:::li 方案一：升级 AWK
用户可以采用 `x cosmo use awk` 命令获取 cosmo 提供的 awk 二进制，当 x-cmd 在环境加载后，该 awk 也会优先使用；或者使用 Homebrew 安装 GAWK（`brew install gawk`）。
:::
:::li 方案二：升级 MacOS 系统
强烈建议用户升级 macOS 版本; 一方面，直至 2024 年新版的 MacOS 仍支持 Intel 版本；另一方面，升级后能及时获取安全更新。
:::
::::
