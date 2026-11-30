---
url: /mod/webtop/rm.md
---
# x webtop rm

删除 webtop 容器

## 例子

删除容器名为 x-webtop-40000 的容器

```sh
x webtop container rm x-webtop-40000
```

删除容器后缀名为 40000 的容器

```sh
x webtop container rm 40000
```

删除容器 ID 为 1c574bbf68f1 的容器

```sh
x webtop container rm --id 1c574bbf68f1
```

## 使用

```sh
x webtop rm <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |
