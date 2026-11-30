---
url: /mod/webtop/run.md
---
# x webtop run

从 webtop 镜像创建并运行新容器

## 例子

从 webtop 镜像中创建一个 ubuntu-kde 桌面系统容器

```sh
x webtop container run ubuntu-kde
```

创建一个 ubuntu-kde 容器并设定 007 为容器的后缀名

```sh
x webtop container run --name 007 ubuntu-kde
```

创建一个 ubuntu-kde 容器并设定使用 40001 端口

```sh
x webtop container run -p 40001 ubuntu-kde
```

## 使用

```sh
x webtop run <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | webtop 镜像 |
