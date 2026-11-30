---
url: /mod/keyring/get_.md
---
# x keyring get_

get 的脚本变体 — 写到变量,适合在脚本里 round-trip 不丢尾字节


::: tip
与 `get` 的差异:密码放进 shell 变量,不直接打印 —— 脚本里没有 `$()` 加尾 \n 的副作用,适合需要原样存回 / 二次处理的场景。
:::


## 例子

把密码放进当前 shell 的 $x_,脚本可接着处理

```sh
x keyring get_ github
```

## 使用

```sh
x keyring get_ [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | service 名 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默认 x-cmd-&lt;UID&gt;) |
