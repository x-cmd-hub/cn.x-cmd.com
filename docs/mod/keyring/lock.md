---
url: /mod/keyring/lock.md
---
# x keyring lock

备用,macOS 真锁;其它 OS no-op + 提示

## 例子

macOS 真锁;Linux / Windows 是 daemon-managed,no-op + 提示

```sh
x keyring lock
```

Windows 锁屏(macOS / Linux 用 OS 自己的:Cmd-Ctrl-Q / Super-L)

```sh
x keyring lock --screen
```

## 使用

```sh
x keyring lock
```