---
url: /mod/dnf/proxy.md
---
# x dnf proxy

显示或更改 dnf 当前使用的代理

## 例子

设置 dnf 使用的代理

```sh
x dnf proxy use http://127.0.0.1:8234
```

设置临时的仅对当前 shell 有效的代理（优先级比 use 高）

```sh
x dnf proxy try http://127.0.0.1:8234
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x dnf proxy use](#x-dnf-proxy-use) | 设置 dnf 使用的代理 |
| [x dnf proxy unuse](#x-dnf-proxy-unuse) | 取消设置 dnf 使用的代理 |
| [x dnf proxy try](#x-dnf-proxy-try) | 设置仅对当前 Shell 有效的代理 |
| [x dnf proxy untry](#x-dnf-proxy-untry) | 取消设置仅对当前 Shell 有效的代理 |
| [x dnf proxy run](#x-dnf-proxy-run) | 运行代理的代码 |


### x dnf proxy use

设置 dnf 使用的代理


- **使用**:

```sh
x dnf proxy use
```

### x dnf proxy unuse

取消设置 dnf 使用的代理


- **使用**:

```sh
x dnf proxy unuse
```

### x dnf proxy try

设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x dnf proxy try
```

### x dnf proxy untry

取消设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x dnf proxy untry
```

### x dnf proxy run

运行代理的代码


- **使用**:

```sh
x dnf proxy run
```