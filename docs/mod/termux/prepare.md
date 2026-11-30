---
url: /mod/termux/prepare.md
---
# x termux prepare

安装必要的包以更好地在 termux 中运行 x-cmd

## 例子

安装所有推荐的包以更好地在 termux 中运行 x-cmd, 等同于 x termux prep all

```sh
x termux prep
```

安装最小的推荐包以更好地在 termux 中运行 x-cmd

```sh
x termux prep min
```

## 使用

```sh
x termux prepare|prep <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要安装的包的集合 ( 默认是 all, 候选: min, all ) |
