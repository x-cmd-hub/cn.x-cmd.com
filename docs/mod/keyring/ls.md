---
url: /mod/keyring/ls.md
---
# x keyring ls

列条目(默认只看当前 UID 自己的);输出 service&lt;TAB&gt;namespace


::: tip
backend 决定枚举能力:keychain 走 `security dump-keychain` awk 解析 (真实列出所有 genp);KWallet 走 `kwalletcli5 -l`;SecretService 没全局 list,只能 `secret-tool search service <svc>`。Linux 下 `-a`(列所有 namespace)经常空,正常。
:::


## 例子

列当前 UID 自己的条目

```sh
x keyring ls
```

只列 service=github 的条目

```sh
x keyring ls github
```

看指定 namespace 下的条目

```sh
x keyring ls --ns alice
```

列所有 namespace(绕过 UID 隔离)

```sh
x keyring ls -a
```

## 使用

```sh
x keyring ls [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 可选 service 过滤 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默认 x-cmd-&lt;UID&gt;) |
| `-a`, `--all` | 列所有 namespace(绕过 UID 隔离) |
