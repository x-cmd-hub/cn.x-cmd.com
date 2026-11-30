---
url: /start/upgrade.md
---

# 升级 latest 版本

## 快速上手

```bash
x upgrade
```

或者，重新运行安装脚本：

```bash
eval "$(curl https://get.x-cmd.com)"
```

## 说明

我们仅发布经过内部严格测试的版本。`latest` 指向的始终是最新稳定版本，安装脚本会自动下载并更新。

**升级方法：**

::::ol
:::li 使用安装脚本
`eval "$(curl https://get.x-cmd.com)"` — 此脚本同时支持首次安装和升级。
:::
:::li 使用 `x upgrade` 命令
该命令会先检查是否有新版本，如有则执行方法 1。
:::
::::

## 升级不会影响已打开的 Shell

为了保证已打开 Shell 的稳定性和正在运行的 POSIX Shell 脚本的可靠性，升级过程不会删除已存在的 x-cmd 代码。已加载旧版本的 Shell 环境不受新版本影响。

::::ol
:::li 场景示例
1. 您已打开一个 Shell (Shell-A)，加载了 `latest` 指向的版本 (例如 v0.1.15)
2. 您执行升级操作，`latest` 更新为 v0.2.0
3. 升级后：
   - Shell-A 继续使用 x-cmd v0.1.15
   - 新打开的 Shell 将使用 x-cmd v0.2.0
:::
:::li 执行升级命令的 Shell 如何处理？
1. 如果执行升级命令的 Shell 未加载 x-cmd，升级后该 Shell 将加载最新版本
2. 如果执行升级命令的 Shell 已加载 x-cmd，升级后该 Shell 不会立即加载最新版本。系统会在该 Shell 中启动一个新的 Shell，并加载最新版本的 x-cmd
:::
::::

## [x-cmd 的运行模式](/start/shell.md)

### x-cmd 作为 POSIX Shell 库

x-cmd 对 POSIX Shell 而言是一个库，而非外部脚本或命令。因此，热插拔非常困难。

曾尝试实现热插拔，但由于环境变量修改频繁（用户在使用 Shell 时也会修改环境变量），且需要保持 x-cmd 的高效运行和代码简洁易维护，最终放弃了该设计。因此，设计避免在一个 Shell 中加载不同版本的 x-cmd，**确保只加载一次**。

### 对于 Nushell, Elvish, Tcsh, Xonsh, Powershell

对于这些 Shell，x-cmd 更像是一个外部命令；目前没有锁定已打开的非 POSIX Shell 中的 x-cmd 版本。

未来，计划在非 POSIX Shell 环境中锁定 x-cmd 版本，以提高环境稳定性。
