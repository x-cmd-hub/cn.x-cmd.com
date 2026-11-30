---
url: /mod/webtop/restart.md
---
# x webtop restart

重启 webtop 容器

## 例子

重启容器名为 x-webtop-40000 的容器

```sh
x webtop container restart x-webtop-40000
```

重启容器后缀名为 40000 的容器

```sh
x webtop container restart 40000
```

重启容器 ID 为 1c574bbf68f1 的容器

```sh
x webtop container restart --id 1c574bbf68f1
```

## 使用

```sh
x webtop restart <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |
