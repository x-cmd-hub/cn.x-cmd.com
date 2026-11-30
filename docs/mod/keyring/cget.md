---
url: /mod/keyring/cget.md
---
# x keyring cget

iCloud Keychain 取(macOS-only;`c` = cloud)—— 不走 login keychain,跨 Apple 设备同步

## 使用

```sh
x keyring cget [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | service 名 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默认 x-cmd-keyring,跨 Apple 设备共享) |
