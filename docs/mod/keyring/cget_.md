---
url: /mod/keyring/cget_.md
---
# x keyring cget_

cget 的脚本变体 — iCloud Keychain 取到变量,适合脚本 round-trip


::: tip
与 `cget` 的差异:密码放进 shell 变量,不直接打印 —— 脚本里没有 `$()` 加尾 \n 的副作用。
:::


## 使用

```sh
x keyring cget_ [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | service 名 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默认 x-cmd-keyring,跨 Apple 设备共享) |
