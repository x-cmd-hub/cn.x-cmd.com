---
url: /mod/pacman/proxy.md
---
# x pacman proxy

显示或更改 pacman 当前使用的代理

## 例子

设置 pacman 使用的代理

```sh
x pacman proxy use --httpx 127.0.0.1:8234
```

设置临时的仅对当前 shell 有效的代理（优先级比 use 高）

```sh
x pacman proxy try --httpx 127.0.0.1:8234
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pacman proxy use](#x-pacman-proxy-use) | 设置 pacman 使用的代理 |
| [x pacman proxy unuse](#x-pacman-proxy-unuse) | 取消设置 pacman 使用的代理 |
| [x pacman proxy try](#x-pacman-proxy-try) | 设置仅对当前 Shell 有效的代理 |
| [x pacman proxy untry](#x-pacman-proxy-untry) | 取消设置仅对当前 Shell 有效的代理 |
| [x pacman proxy run](#x-pacman-proxy-run) | 运行代理的代码 |


### x pacman proxy use

设置 pacman 使用的代理


- **使用**:

```sh
x pacman proxy|--xproxy use
```

### x pacman proxy unuse

取消设置 pacman 使用的代理


- **使用**:

```sh
x pacman proxy|--xproxy unuse
```

### x pacman proxy try

设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x pacman proxy|--xproxy try
```

### x pacman proxy untry

取消设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x pacman proxy|--xproxy untry
```

### x pacman proxy run

运行代理的代码


- **使用**:

```sh
x pacman proxy|--xproxy run
```