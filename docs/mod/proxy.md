---
url: /mod/proxy.md
---
# x proxy

用于设置代理的工具

## 例子

将所有代理相关的环境变量设置为 127.0.0.1:7070

```sh
x proxy set 127.0.0.1:7070
```

解除当前 shell 环境中的所有代理设置

```sh
x proxy unset
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x proxy set](/mod/proxy/set.md) | 设置当前 shell 环境中的代理设置，若没有参数，则显示当前的设置(如 http_proxy, https_proxy) |
| [x proxy unset](/mod/proxy/unset.md) | 解除当前 shell 环境中的所有代理设置 |
| [x proxy ls](/mod/proxy/ls.md) | 显示所有代理相关的环境变量 |
