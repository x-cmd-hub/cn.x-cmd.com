---
url: /mod/slash/run.md
---
# x slash run

通过 x agent request 运行指定的 slash command

## 例子

示例: 运行 review 并传入描述

```sh
x slash run review "Check the changes in this PR"
```

示例: 直接运行并附带描述语句

```sh
/review "Check the changes in this PR"
```

示例: 查看 review 的元信息

```sh
/review --info
```

示例: 查看 review 的完整内容

```sh
/review --cat
```

## 使用

```sh
x slash run [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | slash command 名称 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--info` | 显示 slash command 的元信息，不执行命令 |
| `--cat` | 显示 slash command 的完整内容，不执行命令 |
| `--debug` | 启用调试模式，实时输出 JSON 解析和事件日志 |
| `--quick` | 尽可能快，减少思考过程 |
