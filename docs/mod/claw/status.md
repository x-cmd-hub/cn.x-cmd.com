---
url: /mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

查看网关服务状态


::: tip 默认输出为人类友好的分块文本格式，包含 Overview / Heartbeat / IM Connections / Cron Jobs。
需要机器可读数据时，使用 `x claw status --yaml`。
:::


## 例子

场景: 快速检查网关服务是否运行，以及各 IM 连接和 Agent 状态

```sh
x claw status
```

场景: 输出 YAML 格式供脚本解析

```sh
x claw status --yaml
```

## 使用

```sh
x claw status [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yaml` | 输出机器可读的 YAML 格式（与原 x claw status 行为一致） |
