---
url: /mod/keyring.md
---
# x keyring

系统级加密的本地 note:把密钥 / 凭证 / 关键信息(API token / SSH 私钥 / DB 密码 / TLS 证书 / 服务账号 / 任何不想明文落盘的敏感数据)存入 OS 原生加密凭证库(macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager),受系统级安全保护,本机落盘加密。跨 shell、跨 session 取用,不进 .env / 不进 shell history。每条目 namespace 默认 x-cmd-&lt;UID&gt;。要每访问鉴权 / 网络授权 / 跨设备同步,走 op/bw/vault。


::: tip
使用范围:本机 + 系统级加密 + 落盘 = 小型加密 note。合适:任何你不想明文存的东西 — API token / SSH 私钥 / DB 密码 / recovery code / TLS 客户端证书 / 服务账号。不合适:每访问鉴权 / 网络授权(`op/bw/vault`)/跨设备同步(iCloud Keychain 走 `cget/cset/cls`,或换工具)。
:::

::: tip
UID 命名空间:`--ns` 默认 x-cmd-&lt;UID&gt;。同一 UID 多个脚本写同一个 service 会覆盖(后写赢)。多脚本独立,各自分 `--ns deploy-bot` / `--ns ci-runner`。
:::

::: tip
`set` 密码输入:推荐 `printf '%s' "$pw" | x keyring set ...`(不要 `echo`,带尾换行),或 tty 静默提示。空密码拒。
:::

::: tip
同 UID 脚本能 dump 你所有条目:macOS `security find-generic-password -w` / Linux `secret-tool search` + DBus / Windows `CredEnumerate`。x keyring 不挡这层 —— OS 三都这模型。关键条目别放 OS keychain,真·高敏走 op/bw/vault。
:::

::: tip
`lock` / `unlock` 仅 macOS 真锁;其它 OS 由 daemon / login session 管理,无 CLI 接口。**核心流程是落盘加密,lock/unlock 是备用**。
:::


## 例子

落盘:把 token / 私钥 / 关键信息存进 OS keychain 的 (github, alice) 条目里

```sh
x keyring set github alice
```

取用:$(x keyring get github alice) 在脚本里直接拿到密码

```sh
x keyring get github alice
```

脚本用法:从 stdin 喂密码到 keychain,不在 shell history 留痕

```sh
printf '%s' "$pw" | x keyring set github alice
```

审计:看自己落盘了哪些条目

```sh
x keyring ls
```

备用:macOS 真锁 keychain;Linux / Windows 是 daemon-managed,no-op + 提示

```sh
x keyring lock
```

iCloud Keychain(macOS):跟 `set` 一样,但同步到 Apple 设备

```sh
x keyring cset github alice
```

后端切换:Linux 下用 SecretService / KWallet,macOS 下用 Keychain

```sh
x keyring backend set secret_service
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x keyring get](/mod/keyring/get.md) | 从 keychain 取已落盘的密码 |
| [x keyring get_](/mod/keyring/get_.md) | get 的脚本变体 — 写到变量,适合在脚本里 round-trip 不丢尾字节 |
| [x keyring set](/mod/keyring/set.md) | 把密码写到 keychain:namespace 默认 x-cmd-&lt;UID&gt;。管道喂密码(或 tty 静默提示) |
| [x keyring ls](/mod/keyring/ls.md) | 列条目(默认只看当前 UID 自己的);输出 service&lt;TAB&gt;namespace |
| [x keyring rm](/mod/keyring/rm.md) | 删除条目 |
| [x keyring lock](/mod/keyring/lock.md) | 备用,macOS 真锁;其它 OS no-op + 提示 |
| [x keyring unlock](/mod/keyring/unlock.md) | 备用,macOS 真解锁;其它 OS no-op + 提示(daemon-managed) |
| [x keyring cget](/mod/keyring/cget.md) | iCloud Keychain 取(macOS-only;`c` = cloud)—— 不走 login keychain,跨 Apple 设备同步 |
| [x keyring cget_](/mod/keyring/cget_.md) | cget 的脚本变体 — iCloud Keychain 取到变量,适合脚本 round-trip |
| [x keyring cset](/mod/keyring/cset.md) | iCloud Keychain 写(macOS-only)—— 同步到 Apple 设备 |
| [x keyring cls](/mod/keyring/cls.md) | iCloud Keychain 列(macOS-only) |
| [x keyring crm](/mod/keyring/crm.md) | iCloud Keychain 删除(macOS-only) |
| [x keyring backend](/mod/keyring/backend.md) | 切换 / 查询 OS 后端(keychain / secret_service / kwallet / windows / null) |
