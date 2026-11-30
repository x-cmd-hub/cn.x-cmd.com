---
url: /start/pkg-management.md
---

# X-CMD PKG 介绍及横向对比

X-CMD 的模块除了充分组合利用 POSIX Shell、AWK 以及一系列 Unix 系预装工具的强大能力，还使用了大量强大的外部工具（如 jq、yq、jj、fzf 等）。

力图直接以安全、最小环境影响的方式解决这些外部工具依赖的下载和安装；而不是把这些依赖安装留给用户，更不希望因此给 root 用户增加麻烦。

最近三年开发期间，调研了多个主流方案。以下对比并非为了得出优劣，仅为引出 pkg 的设计理念、适用场景。

## [`x pkg`](/pkg/.md) 的特点/设计理念

<!-- > [pkg 元数据介绍](/pkg/meta.md) · [pkg 软件包来源](/pkg/source.md) · [pkg 实现细节](/pkg/impl.md) -->

::::ul
:::li 跨平台支持
在 Windows、Linux、MacOS 上可用（以后增加对 BSD 类系统的支持）
:::

:::li 精简 pkg 数目和版本
节省精力以实施更多的供应链监控：

- 在覆盖主流开发、系统运维场景前提下，数目尽量少
- 在涵盖正被维护的主流版本的前提下，软件版本尽量少
- pkg 没有覆盖的软件和版本，通过引入其它生态来满足需求
:::

:::li 减少 Overhead
降低下载体积、加载时间、启动时间的开销
:::

:::li 最小化环境改变
尽量减少对环境的改变；如果无法避免变化，应显式说明，以避免引入可能导致 bug 的意外（No surprise）。
:::
::::

## [`x pkg`](/pkg/.md) vs 系统包管理工具

系统包管理工具指 apt、dnf/yum、pacman 等由系统发行厂家提供的包管理工具。

::::ul
:::li 系统包管理的优势
1. 相对稳定、可靠，与操作系统的集成度最高
2. x-cmd 已以模块形式围绕日常使用进行了增强：[apt](/mod/apt.md)/[yum](/mod/yum.md)/[dnf](/mod/dnf.md)/[pacman](/mod/pacman.md)
:::
::::

### 系统包管理的限制

::::ul
:::li 需要 root 特权
- 产品级运维场景，有时并不具备使用 root，或者被要求尽量避免使用
- 更新软件 A 可能顺带更新一系列系统依赖 B、C、D，而这些依赖更新可能导致已有软件运作异常，增加破坏系统稳定性的变量
- 在运维场景中，曾看到过系统依赖更新所导致的软件问题，这些问题不巧地发生在交付或客户演示现场
- 为了一个 jq、fzf、traceroute 冒风险改变系统依赖，不值当
- 高风险导致低工作效率
:::

:::li 旧系统版本较旧
以 fzf 为例，2024年10月9日最新版是 <u>0.55.0</u>：

| 系统 | fzf 版本 |
|------|----------|
| ubuntu 22.04 (LTS, 支持至2027) | 0.29.0 |
| ubuntu 24.04 | 0.44.1 |

- 不同软件在不同定位的系统发行版的更新，是场景定位、发布/审查成本综合博弈的结果
- 不同的使用场景，最合适的安装方式不一样；顺应这种多样性会带来使用成本，[x install](/install/.md) 的出现就是要降低这种成本
- 太旧的软件版本会降低工作效率，也会让用户重蹈已知的 bug
- 不一致会导致很多潜在的 bug 和使用问题：脚本中间工具出现不支持的参数、用户遇到未知的参数错误、参数失效导致难以复现的故障
:::
::::

### 总结

上述工具细节，不是工作中想花时间的地方。x-cmd pkg 只需多占用 HOME 目录空间，就能：

- 让工具版本在一个时间内保持一致
- 在安全前提下，使用较新版本的特性
- 最大程度避免重蹈旧版本的已知 bug

## [`x pkg`](/pkg/.md) vs nix | brew

1. 在 windows 都不可用
2. 虽然使用时并不需要特权，但安装时需要特权
3. 运维人员没有 root 特权，或者为了减少对系统依赖的冲击而被要求尽量避免使用 root 特权；因此自然谈不上在运维目标环境中安装 nix 和 brew
4. 安装所带来的 overhead 有点大，不适合在小容器内使用

## [`x pkg`](/pkg/.md) vs [pixi](/mod/pixi.md) | [asdf](/mod/asdf.md) | [pkgx](/mod/pkgx.md)

| feature | pixi | [`x pkg`](/pkg/.md) | asdf |
| --- | --- | --- | --- |
| 开发语言 | rust | posix shell | bash |
| 发布压缩体积和依赖 | 10MB | 小于1.5MB | 3.3MB |
| 软件总数 | 30000+ | 600+ | 800+ |
| alpine容器 | 不少常用工具不能运行 | 除了极少数工具，都能运行 | 不能运行，需要安装 bash 和 git |
| 生态维护 | conda，商业与社区 | x-cmd 团队 | 社区 |

### 对比说明

::::ul
:::li Alpine 指标
- Alpine 容器的重度用户，因此在 Alpine 容器内的适用性，是一项关键设计指标
- 理论上，容器用户不应该直接跑进容器进行运维；但实际测试和开发场景中，这种需求很难避免
:::

:::li Pixi
- Pixi 基于 conda 生态：数量多，质量高
- 采用 Rust 开发：从体积、启动效率、用户体验上，都非常出色
- pixi 当前最大的问题是很多常用工具在 Alpine 无法使用（如 jq）
- conda 生态在 OpenBSD、FreeBSD、NetBSD 不可用；而这一直是 x-cmd pkg 的目标
- x-cmd 当前视 pixi 为 pkg 的互补：部分 x-cmd 模块已使用 pixi 上的工具，如 [btop](/mod/btop.md)、[htop](/mod/htop.md)，这些包和工具并没有在 x-cmd pkg 中引入
:::

:::li pkgx
- 很好的工具，由 Brew 的开发者发起，使用 Typescript 开发
- 包总数在 1500+ 左右
- 最大问题：不能用于 windows 以及 Alpine
- 提供了 pkgx 模块，帮助有兴趣的用户快速安装和启用，增加了 TUI
:::
::::

### pkg 与上述生态的互补及开发准则

本小节的软件与 x-cmd pkg 的目标场景和设计理念最为接近，日后的开发准则：

1. 控制 pkg 的管理范围；pixi/conda 和 pkgx 能够完美覆盖的软件，在下述第2点的前提下，pkg 都不会引入
2. 降低用户的选择成本：
   - 强化 [x install](/install/.md)，统一工具/包名，所有安装方法一目了然
   - 通过模块包装综合评估下认为最好、最快、最安全的使用方式
   - 除非有系统环境影响、安全等显著因素，尽量不让用户纠结 xx 包是采用 pkg、pixi 还是 pkgx 更好的问题

### asdf

**有 asdf 珠玉在前，为何当初还要开发 x-cmd pkg**

::::ul
:::li 依赖 bash
asdf 采用 bash 开发，需要环境中有 bash
:::

:::li 依赖 git
asdf 的安装依赖 git：

- asdf 面向的是开发场景，依赖 git 的技术决策无可厚非
- x-cmd 以运维场景为假设：
  - 在运维机器，很少预装 git —— 假设的最小化环境是 Alpine 镜像
  - 2022年没有找到 git 的 portable 方案和成熟的替代方案 —— 直到 jj 项目以及 pixi 项目的出现；当前 [asdf 模块](/mod/asdf.md)以此解决 git 依赖问题
  - 为了安装一个可能不到 <u>1MB</u> 的工具软件而下载安装 <u>40MB+</u> 的 git，这个 overhead 有点大
:::

:::li 网络问题
asdf 的元数据以 git 来管理，而软件包的下载地址不少都在中国地区以外；因此很难对中国地区进行网络加速。
:::
::::

**x-cmd 提供 [asdf 模块](/mod/asdf.md)**，用于增强 asdf 的使用体验

1. 提供 TUI，方便用户以交互形式浏览和安装包/工具
2. 当本地环境没有 git 时，x-cmd 利用 pkg 下载 jj，以此替代 asdf 的 git 依赖：
   - 不会安装 jj，以减少对环境的影响
   - 如果需要在当前环境直接使用 jj，可以采用 `x env try jj`；如果需要在当前用户空间安装，则可以采用 `x env use jj`
3. 一旦激活 asdf 模块，x-cmd 会自动加载 asdf 的配置，用户不再需要额外在 shell 配置文件中管理 asdf 的启动代码

**asdf 的独特价值**

asdf 内部实现使用了 nvm/rbenv/pyenv，因此能够识别其配置文件：

- 上述工具积累了大量的开发者用户
- x-cmd 的 env 工具并不会兼容此类配置文件；asdf 将是一个省心且有效的多合一工具
- 当前，x-cmd 并没有在除 asdf 模块中使用 asdf 的包和工具

:::details 其他使用方式 {open}
1. 直接使用 `x install asdf` 来安装 asdf
2. 如果环境没有 asdf 所依赖的 git，x-cmd 会通过本身包管理系统在不影响全局环境的前提下，安装一个 git
3. 设计了 asdf 模块，直接使用 `x asdf`，如果本地没有 asdf 模块，会自动触发官方的 asdf 安装
:::

## 其他有趣的方向

::::ul
:::li wasm
- 一直在密切留意 wasm 的进展
- 当前 x-cmd 已加入 [wasmer](/pkg/wasmer.md)、[wasmedge](/pkg/wasmedge.md)、[wasmtime](/pkg/wasmtime.md)
- 当前的 wasm 运行体积不小，而且启动时间和运行时间仍差强人意
- 跨平台的统一安全模型是 wasm 最重要的亮点 —— 对此充满期待
:::

:::li cosmo
[cosmo](/mod/cosmo.md) 由传奇工程师 [Justine Tunney](https://justine.lol) 开发，是最近几年崛起的一个惊人的、完成度相当高的项目。

最近已加入同名模块：
- 集成一些功能，用于解决使用 cosmo 体系时遇到的常见问题
- 自动下载，并提供将 cosmo 应用进行全局和系统安装的方案
- 提供 TUI 交互应用，以及命令补全

当前 [cosmo](/mod/cosmo.md) 生态已提供超过 100 个常用工具软件。
:::

:::li 容器与隔离技术
容器（docker、podman、bwrap）以及 chroot/proot：
- 这些工具和技术都非常出色，但只能用在 Linux
- 一直留意 rootless container
- x-cmd 已在模块中有所展现上述这些工具的强大实力
:::
::::

## 使用 [x install](/install/.md) 模块，选择上述所有安装方法

1. 起初是为了汇总全部 `curl | sh` 形式的官方安装脚本，以避免频繁去搜索相应软件的官网复制粘贴
2. 后面计划将所有上述这些工具所能安装的常用软件（并非全部），名称统一，然后整合到 install 模块
3. 直接使用 `x install <软件名>` 来安装软件
4. 安装时会罗列当前系统适合的安装方式，由用户选择合适的方式
5. 工作量不小，正在逐步整理

## 进一步阅读

- 在线交互查看当前所有收录的 pkg：[pkg 交互列表](/pkg/.md)
- [install](/install/.md) 用于统一软件名录，并罗列相应的数据
- [提交新的 pkg](/pkg/submit.md)

## FAQ

:::details x-cmd 的核心目标 {open}
很多朋友是因为 x-cmd 能够下载数百个软件工具而认识 x-cmd，但这并非 x-cmd 的本质和核心目标。

1. 提供一个小型而稳健的 posix-shell 库，可以在当前绝大多数有 posix-shell 环境下使用
2. 在 1 的基础上，开发一些传统命令轻量封装，以提升用户体验
3. 可以让用户一键部署自己或者队友的 python/js 等脚本，自动解决下载以及依赖问题

在 2 和 3 的时候，分别遇到了相关二进制缺失需要安装的问题。两年立项时的方案：

1. 如果工具能够用 shell 和 awk 脚本解决，尽量编写模块替换
2. 最早提供了静态编译下的二进制，计划精挑细选 50 个功能强大且有代表性的二进制，为此专门设计了 static-build 模块
3. 随着数目增多，以及 static-build 不能满足更多需求，两年前不得不试着开发 pkg 模块
:::

:::details Windows 上的包管理 —— scoop、winget、choco {open}
- 只能在 windows 上使用
- x-cmd 已封装对应的模块，增加了补全和 TUI 界面
:::

:::details 摘要 {open}
1. x-cmd pkg 的目标是提供官方安全和来源审核，并以透明的方式（github、npm）提供二进制软件的安装
   - x-cmd 本来不想做包管理，但因为本身需要在最小化环境以尽量低入侵性方式（只依赖最小化最基本的 posix 命令环境）安装工具，以这个为目标设计了 pkg
   - x-cmd/pkg 从来没想过要取代任何现有的第三方包管理工具，更遑论系统包管理工具
   - x-cmd pkg 已有 500 个软件，虽然仍计划继续增加，但不打算变成一个全方位的包管理工具 —— 只提供合乎 x-cmd 用户场景和需求的安装包
   - 现在 pkg 多了一个目标，就是为 x-cmd 的 LLM 模块提供更多的来自开源软件的行动力
2. x-cmd 技术本质是一堆 shell 库，因此采用 `x <mod>` 的形态封装并增强了现有的包管理工具，例如增加了本地和远程包信息的查看与交互，可采用开源安全情报（osv、kve、shodan）和工具（osv-scanner、grype）进行漏洞预防，快速设置 proxy 和切换镜像：
   - 系统包管理：[apt](/mod/apt.md)、[yum](/mod/yum.md)、[dnf](/mod/dnf.md)、[pacman](/mod/pacman.md) ...
   - 开发工具管理：[asdf](/mod/asdf.md)
   - 第三方包管理：[brew](/mod/brew.md)、[scoop](/mod/scoop.md)
   - wasm 体系：[wasmer](/pkg/wasmer.md)、[wasmedge](/pkg/wasmedge.md)、[wasmtime](/pkg/wasmtime.md) 等
   - [cosmo](/mod/cosmo.md) 体系
3. [install](/install/.md)：
   - 起初是为了汇总全部 `curl | sh` 形式的官方安装脚本
   - 现在计划将所有上述这些工具所能安装的常用软件名称统一，整合到 install 模块
:::

