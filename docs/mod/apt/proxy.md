---
url: /mod/apt/proxy.md
---
# x apt proxy

显示或更改 apt 当前使用的代理

## 例子

设置 apt 使用的代理

```sh
x apt proxy use http://127.0.0.1:8234
```

设置临时的仅对当前 shell 有效的代理（优先级比 use 高）

```sh
x apt proxy try http://127.0.0.1:8234
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x apt proxy use](#x-apt-proxy-use) | 设置 apt 使用的代理 |
| [x apt proxy unuse](#x-apt-proxy-unuse) | 取消设置 apt 使用的代理 |
| [x apt proxy try](#x-apt-proxy-try) | 设置仅对当前 Shell 有效的代理 |
| [x apt proxy untry](#x-apt-proxy-untry) | 取消设置仅对当前 Shell 有效的代理 |
| [x apt proxy run](#x-apt-proxy-run) | 运行代理的代码 |


### x apt proxy use

设置 apt 使用的代理


- **使用**:

```sh
x apt proxy use
```

### x apt proxy unuse

取消设置 apt 使用的代理


- **使用**:

```sh
x apt proxy unuse
```

### x apt proxy try

设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x apt proxy try
```

### x apt proxy untry

取消设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x apt proxy untry
```

### x apt proxy run

运行代理的代码


- **使用**:

```sh
x apt proxy run
```