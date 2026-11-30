---
url: /mod/webtop/start.md
---
# x webtop start

启动已停止的 webtop 容器

## 例子

启动容器名为 x-webtop-40000 的容器

```sh
x webtop container start x-webtop-40000
```

启动容器后缀名为 40000 的容器

```sh
x webtop container start 40000
```

启动容器 ID 为 1c574bbf68f1 的容器

```sh
x webtop container start --id 1c574bbf68f1
```

## 使用

```sh
x webtop start <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |
