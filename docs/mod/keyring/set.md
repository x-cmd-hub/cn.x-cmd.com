---
url: /mod/keyring/set.md
---
# x keyring set

把密码写到 keychain:namespace 默认 x-cmd-&lt;UID&gt;。管道喂密码(或 tty 静默提示)


::: tip
位置参数顺序:service 在前,可选 password 在后。namespace 不再是位置参数 —— 走 `--ns`。
:::


## 例子

tty 上静默提示输密码

```sh
x keyring set github alice
```

脚本里 pipe stdin(推荐 printf,不要 echo)

```sh
printf '%s' "$pw" | x keyring set github alice
```

覆盖默认 namespace,让 deploy 脚本独立于 x-cmd-&lt;UID&gt;

```sh
x keyring set --ns deploy-bot github alice
```

## 使用

```sh
x keyring set [FLAGS] <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | service 名 |
| `#2` | password(留空从 stdin / tty 提示) |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默认 x-cmd-&lt;UID&gt;) |
