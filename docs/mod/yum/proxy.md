---
url: /mod/yum/proxy.md
---
# x yum proxy

显示或更改 yum 当前使用的代理

## 例子

设置 yum 使用的代理

```sh
x yum proxy use http://127.0.0.1:8234
```

设置临时的仅对当前 shell 有效的代理（优先级比 use 高）

```sh
x yum proxy try http://127.0.0.1:8234
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x yum proxy use](#x-yum-proxy-use) | 设置 yum 使用的代理 |
| [x yum proxy unuse](#x-yum-proxy-unuse) | 取消设置 yum 使用的代理 |
| [x yum proxy try](#x-yum-proxy-try) | 设置仅对当前 Shell 有效的代理 |
| [x yum proxy untry](#x-yum-proxy-untry) | 取消设置仅对当前 Shell 有效的代理 |
| [x yum proxy run](#x-yum-proxy-run) | 运行代理的代码 |


### x yum proxy use

设置 yum 使用的代理


- **使用**:

```sh
x yum proxy|--xproxy use
```

### x yum proxy unuse

取消设置 yum 使用的代理


- **使用**:

```sh
x yum proxy|--xproxy unuse
```

### x yum proxy try

设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x yum proxy|--xproxy try
```

### x yum proxy untry

取消设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x yum proxy|--xproxy untry
```

### x yum proxy run

运行代理的代码


- **使用**:

```sh
x yum proxy|--xproxy run
```