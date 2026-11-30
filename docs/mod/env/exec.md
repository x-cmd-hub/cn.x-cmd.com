---
url: /mod/env/exec.md
---
# x env exec

使用指定 pkg 应用运行可执行文件

## 例子

使用 v18.12.0 版的 node 运行 helloworld.js 文件

```sh
x env exec node=v18.12.0 -- node helloworld.js
```

## 使用

```sh
x env exec <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 可执行文件的路径 |
