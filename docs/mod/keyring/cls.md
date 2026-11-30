---
url: /mod/keyring/cls.md
---
# x keyring cls

iCloud Keychain 列(macOS-only)


::: tip
解析 `security dump-keychain` 输出(默认搜索列表包含 iCloud),跟 `ls` 一样过滤。当前 namespace 默认;`-a` 列全部。
:::


## 使用

```sh
x keyring cls [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 可选 service 过滤 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默认 x-cmd-keyring,跨 Apple 设备共享) |
| `-a`, `--all` | 列所有 namespace |
