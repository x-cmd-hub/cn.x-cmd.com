---
url: /mod/keyring/get.md
---
# x keyring get

从 keychain 取已落盘的密码

## 例子

namespace 默认 x-cmd-&lt;UID&gt;;用 --ns 看其他 namespace 的条目

```sh
x keyring get --ns alice github
```

## 使用

```sh
x keyring get [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | service 名 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默认 x-cmd-&lt;UID&gt;) |
