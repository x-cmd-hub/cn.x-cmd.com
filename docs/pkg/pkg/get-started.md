---
url: /pkg/get-started.md
---

# X-CMD Package Get Started

## 目标

X-CMD pkg 体系的引入是为了解决如下几个问题:

1. 为 X-CMD 模块提供安全、可靠、高效的二进制工具支持
2. 以轻量级的方式，为工程师提供无需特权（root 权限）的二进制工具下载和安装支持
3. 保证在中国地区网络的可用性 -- 特地对中国地区进行托管和加速

## `env` 模块

在具体的实现过程，我们把大量的包安装管理逻辑全部放在了 `pkg` 模块，另外，我们还在 `pkg` 引入很多功能。例如 `sphere` 的概念 ( pkgsphere, 这个名称灵感来自 biosphere II ), 可以让用户将 `pkg` 安装在不同的 `sphere` 内。
<br>用户根据工作需要，选择激活相应的 `sphere` 环境 -- 这个功能会在日后推出的 [`ws`](/mod/ws.md) 等模块中得到更好的支持。

**正因为 `pkg` 模块相对复杂 -- 我们引入了 [env](/mod/env.md) 模块，`env` 模块的接口和概念相对会更加简单:**

<div style="white-space: nowrap;">

| 描述 | 命令 |
|-----|------|
| 交互式查看可安装的 package | [x env](/mod/env.md) |
| 查看已安装的 package | [x env ls](/mod/env/ls.md) |
| 安装 package | [x env use](/mod/env/use.md) &lt;package> |
| 卸载 package<br>回收空间 | [x env unuse](/mod/env/unuse.md) &lt;package> <br> [x env gc](/mod/env/gc.md) &lt;package> |
| 仅在当前 Shell 安装使用 package  | [x env try](/mod/env/try.md) &lt;package> <br> [x env untry](/mod/env/untry.md) &lt;package> |

</div>

## 一般使用

对于常用的 pkg，例如 [jq](/pkg/jq.md) :

1. **直接使用** : 通过 `x jq` 直接运行
2. **全局安装** : `x env use jq` 后使用 `jq` 命令
3. **临时安装** : `x env try jq` 后使用 `jq` 命令 ( 通过改变当前环境变量 PATH 以在当前会话的 Shell 生效 )

## 使用说明

1. 通常来说，用户不需要使用 `env` 或 `pkg` 安装软件，用户只需要 `x <软件名称>`，x-cmd 就会**按需下载软件包**，然后直接执行。<br>**但注意并非安装软件**，即不能直接以 `<软件名称>` 进行使用，这种模式下软件只能通过 `x <软件名称>` 来调用，<u>该模式使用便捷，并且不会污染用户的环境</u>。
2. 用户也可以选择安装软件，同样以 jq 为例，`x env try jq`，就是将安装 `jq` 在当前环境，此时用户可以用 `jq` 即 `<软件名称>` 来使用软件。这种方式安装的软件，其实是在当前 shell 的环境变量进行修改。但不会影响其它的 shell。
3. 使用 `x env use jq` 这种全局安装的方式，即将 `jq` 的二进制会加入到 x-cmd 的 bin 目录（该目录会在 x-cmd 加载时自动添加到 `$PATH` ），所以此时其它的 shell 都可以进行使用。

上述情况 3 中会存在极少数的例外 -- 要求安装后使用时<u>还对环境变量有要求的软件</u>。
<br>例如，早期版本的 Java 环境需要设置 `JAVA_HOME`.
<br>这个时候，只有当前 shell（调用 `x env use` 的 shell ）以及之后新启动的 shell 环境加载了相关的环境变量，别的 shell 环境只是感知到 Java 的二进制存在，但环境没有配置 `JAVA_HOME`。这个时候，用户可以重启对应的 shell 环境，或者使用 `x env boot java`，即可。

上述设计流程复杂，但这是无法避免的。对于大部分用户来说，只需要使用 `x <软件名称>` 即可。而需要管理多个版本多个软件的用户，并且在该软件还有环境变量要求（并不多）。x-cmd 正确处理的方法是暴露这个问题，并以最高效和清晰的方式部分地解决问题。剩余需要用户定制和决策的复杂性（灵活性）还是需要用户来把握。

---

**部分 `pkg` 我们甚至会为此提供同名的模块进行增强:**

- 例如，最近我们打算对 jq 进行 AI 增强，因此我们提供了 [jq](/mod/jq.md) 模块
- 用户直接 `x jq` 调用了 jq 模块，jq 模块会使用 x-cmd 的 pkg 体系，按需下载 jq 这个包；在 jq 二进制上，结合 x-cmd 的能力，进行增强
- 如果用户想直接调用原生的 jq，通过安装 package 直接 `jq` 即可, 如果需要安装:
  - 可以使用 `x env use jq` 或 `x env try jq`
  - 或者采用 [`x install jq`](/install/jq.md) : x-cmd 将使用 [install](/mod/install.md) 模块竭尽全力协助你找到最适合的安装方式
