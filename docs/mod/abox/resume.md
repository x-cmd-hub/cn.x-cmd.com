---
url: /mod/abox/resume.md
---
# x abox resume

恢复指定的 abox 容器


::: tip 恢复被暂停的容器，继续运行其进程。
如果不指定容器名称，默认恢复名为 "abox-0" 的容器。
:::


## 例子

恢复默认容器

```sh
x abox resume
```

恢复名为 mybox 的容器

```sh
x abox resume mybox
```

## 使用

```sh
x abox resume <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器名称（可选，默认为 abox-0） |
