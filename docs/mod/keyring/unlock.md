---
url: /mod/keyring/unlock.md
---
# x keyring unlock

备用,macOS 真解锁;其它 OS no-op + 提示(daemon-managed)


::: tip
macOS-only:其它 OS 由 daemon / login session 管理,无 CLI unlock。Linux secret_service / kwallet 自动在 user login 时 unlock;Windows CM 在 user logon 时 unlock。要强制重新解锁,登出再登入。
:::


## 例子

macOS 提示输密码;其它 OS no-op + 提示

```sh
x keyring unlock
```

macOS 脚本里 pipe 一次密码解锁

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## 使用

```sh
x keyring unlock
```