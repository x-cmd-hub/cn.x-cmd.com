---
url: /mod/abox/stop.md
---
# x abox stop

停止指定的 abox 容器


::: tip
如果不指定容器名称，默认停止名为 "abox-0" 的容器。
:::


## 例子

停止默认容器 abox-0

```sh
x abox stop
```

停止名为 mybox 的容器

```sh
x abox stop mybox
```

## 使用

```sh
x abox stop <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器名称（可选，默认为 abox-0） |
