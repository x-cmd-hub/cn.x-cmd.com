---
url: /mod/install/--run.md
---
# x install --run

运行安装命令安装软件（默认交互式选择）

## 例子

交互式选择并运行 Git 的安装命令

```sh
x install git
```

自动使用 brew 安装 jq

```sh
x install --auto brew/jq
```

自动选择最佳方式安装 bun

```sh
x install --auto best/bun
```

## 使用

```sh
x install --run [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件名，或带前缀格式如 brew/jq、sys/git、best/bun |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--auto` | 根据前缀自动路由（brew/*、apt/*、npm/*、sys/*、best/* 等） |
