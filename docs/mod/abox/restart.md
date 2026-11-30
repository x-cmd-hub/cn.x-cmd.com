---
url: /mod/abox/restart.md
---
# x abox restart

重启指定的 abox 容器


::: tip
如果不指定容器名称，默认重启名为 "abox-0" 的容器。
:::


## 例子

重启默认容器 abox-0

```sh
x abox restart
```

重启名为 mybox 的容器

```sh
x abox restart mybox
```

## 使用

```sh
x abox restart <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器名称（可选，默认为 abox-0） |
