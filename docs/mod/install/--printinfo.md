---
url: /mod/install/--printinfo.md
---
# x install --printinfo

打印软件的详细信息和所有安装方法（不执行）

## 例子

打印 bun 的详细信息和所有安装方法

```sh
x install --printinfo bun
```

以 JSON 格式输出 bun 的详细信息和所有安装方法

```sh
x install --printinfo --json bun
```

## 使用

```sh
x install --printinfo|--cat [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要查询的软件名 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出（供 AI Agent 使用） |
| `--yml` | 以 YAML 格式输出 |
