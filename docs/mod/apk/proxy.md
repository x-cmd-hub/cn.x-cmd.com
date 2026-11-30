---
url: /mod/apk/proxy.md
---
# x apk proxy

显示或更改 apk 当前使用的代理

## 例子

设置 apk 使用的代理

```sh
x apk proxy use http://127.0.0.1:8234
```

设置临时的仅对当前 shell 有效的代理（优先级比 use 高）

```sh
x apk proxy try http://127.0.0.1:8234
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | 设置 apk 使用的代理 |
| [x apk proxy unuse](#x-apk-proxy-unuse) | 取消设置 apk 使用的代理 |
| [x apk proxy try](#x-apk-proxy-try) | 设置仅对当前 Shell 有效的代理 |
| [x apk proxy untry](#x-apk-proxy-untry) | 取消设置仅对当前 Shell 有效的代理 |
| [x apk proxy run](#x-apk-proxy-run) | 运行代理的代码 |


### x apk proxy use

设置 apk 使用的代理


- **使用**:

```sh
x apk proxy use
```

### x apk proxy unuse

取消设置 apk 使用的代理


- **使用**:

```sh
x apk proxy unuse
```

### x apk proxy try

设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x apk proxy try
```

### x apk proxy untry

取消设置仅对当前 Shell 有效的代理


- **使用**:

```sh
x apk proxy untry
```

### x apk proxy run

运行代理的代码


- **使用**:

```sh
x apk proxy run
```