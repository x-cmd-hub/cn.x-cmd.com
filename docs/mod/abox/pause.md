---
url: /mod/abox/pause.md
---
# x abox pause

暂停指定的 abox 容器


::: tip 暂停容器会冻结其进程，但不停止容器。
如果不指定容器名称，默认暂停名为 "abox-0" 的容器。
:::


## 例子

暂停默认容器

```sh
x abox pause
```

暂停名为 mybox 的容器

```sh
x abox pause mybox
```

## 使用

```sh
x abox pause <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器名称（可选，默认为 abox-0） |
