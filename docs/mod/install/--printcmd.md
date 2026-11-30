---
url: /mod/install/--printcmd.md
---
# x install --printcmd

仅打印软件的安装命令（不执行）

## 例子

打印 bun 的所有安装方法

```sh
x install --printcmd bun
```

以 JSON 格式打印 bun 的所有安装方法

```sh
x install --printcmd --json bun
```

## 使用

```sh
x install --printcmd|--dry-run [FLAGS] <#1>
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
