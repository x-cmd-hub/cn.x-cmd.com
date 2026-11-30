---
url: /mod/keyring/cset.md
---
# x keyring cset

iCloud Keychain 写(macOS-only)—— 同步到 Apple 设备


::: tip
需要 iCloud Keychain 系统设置打开。Linux / Windows 上 `x keyring cset` 直接 exit 64。
:::


## 使用

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | service 名 |
| `#2` | password(留空从 stdin / tty 提示) |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默认 x-cmd-keyring,跨 Apple 设备共享) |
