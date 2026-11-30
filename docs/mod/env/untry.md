---
url: /mod/env/untry.md
---
# x env untry

从当前 shell 会话中移除指定包。底层调用 `x pkg untry`。

## 例子

在当前 shell 的会话中取消 `try` 的 bun 和 go

```sh
x env untry bun go
```

## 使用

```sh
x env untry [OPTIONS] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | pkg 应用及其版本，格式：&lt;软件包名&gt;=&lt;版本号&gt; |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |
