---
url: /mod/claw/log.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> log

查看网关服务日志（按时间线排序）


::: tip 日志包含所有 IM 平台的消息处理和心跳记录。
默认显示最近 50 条日志，并接入实时 tail。

支持多行日志条目（如 Agent 输出）。

默认会隐藏 `D|claw:` 的 debug 日志，使用 --debug 可显示全部。

心搏日志带有 [HB] 前缀，便于区分。
:::


## 例子

场景: 实时查看最近 50 条日志，排查最近的消息处理或心跳问题

```sh
x claw log
```

场景: 查看最近 30 分钟的日志

```sh
x claw log --since 30m
```

场景: 查看最近 100 条日志条目

```sh
x claw log --last 100
```

场景: 查看完整历史日志

```sh
x claw log --all
```

场景: 查看完整日志，包括 claw debug 信息

```sh
x claw log --debug
```

## 使用

```sh
x claw log [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--since` |  | 只输出指定时间以来的日志 |
| `--last` |  | 只输出最近 N 个顶层日志条目 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--all` | 输出完整历史日志（默认只显示最近 50 条） |
| `--debug` | 显示 claw 模块的 debug 日志（默认隐藏） |
