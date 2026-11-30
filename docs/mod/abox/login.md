---
url: /mod/abox/login.md
---
# x abox login

登录到容器（启动 bash）


::: tip 在容器中启动一个 bash shell，用于直接操作容器。
如果不指定容器名称，默认登录名为 "abox-0" 的容器。
:::


## 例子

登录到默认容器

```sh
x abox login
```

登录到名为 mybox 的容器

```sh
x abox login mybox
```

## 使用

```sh
x abox login <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器名称（可选，默认为 abox-0） |
