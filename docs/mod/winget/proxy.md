---
url: /mod/winget/proxy.md
---
# x winget proxy

显示或更改 winget 当前使用的代理

## 例子

设置 winget 使用的代理

```sh
x winget proxy use http://127.0.0.1:8234
```

设置临时的仅对当前 shell 有效的代理（优先级比 use 高）

```sh
x winget proxy try http://127.0.0.1:8234
```

## 使用

```sh
x winget proxy
```