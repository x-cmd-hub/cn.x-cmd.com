---
url: /mod/scoop/proxy.md
---
# x scoop proxy

通过 x-cmd proxy 模块使用代理

## 例子

设置 Scoop 使用的代理

```sh
x scoop proxy use http://127.0.0.1:8234
```

设置临时的仅对当前 shell 有效的代理（优先级比 use 高）

```sh
x scoop proxy try http://127.0.0.1:8234
```

## 使用

```sh
x scoop proxy
```