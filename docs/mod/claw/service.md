---
url: /mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

管理 x claw 后台服务


::: tip 也可以通过 x claw start/stop/restart/status/log 直接调用对应服务操作。
install/uninstall 用于注册或移除开机自启动。
:::


## 例子

示例: 启动 claw 后台服务

```sh
x claw service start
```

示例: 注册 claw 开机自启动

```sh
x claw service install
```

示例: 移除 claw 开机自启动

```sh
x claw service uninstall
```

示例: 查看 claw 服务状态

```sh
x claw service status
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | 启动 x claw 后台服务 |
| [x claw service stop](#x-claw-service-stop) | 停止 x claw 后台服务 |
| [x claw service restart](#x-claw-service-restart) | 重启 x claw 后台服务 |
| [x claw service status](#x-claw-service-status) | 查看 x claw 服务状态 |
| [x claw service log](#x-claw-service-log) | 查看 x claw 服务日志 |
| [x claw service install](#x-claw-service-install) | 注册 x claw 开机自启动 |
| [x claw service uninstall](#x-claw-service-uninstall) | 移除 x claw 开机自启动 |


### x claw service start

启动 x claw 后台服务



::: tip 仅启动 x-claw-service 后台服务，不会自动连接任何 IM 平台。
启动后可通过 `x claw connect <im>` 连接指定平台，例如：

  x claw connect weixin

  x claw connect telegram

  x claw connect qywx

  x claw connect feishu:groups

  x claw connect feishu:oc_xxx

如果启动时检测到有已激活的 IM 聊天，服务心跳会自动保持其连接；

如果没有，会提示一个推荐的可连接平台。
:::


- **例子**:

场景: 启动 claw 后台服务

```sh
x claw start
```

场景: 启动后手动连接微信

```sh
x claw connect weixin
```

场景: 启动后手动连接飞书所有群聊

```sh
x claw connect feishu:groups
```

- **使用**:

```sh
x claw service start
```

### x claw service stop

停止 x claw 后台服务



::: tip
停止 X-Claw 后台服务及心跳进程。如需断开 IM 连接，请使用 `x claw disconnect`。
:::


- **例子**:

场景: 完全停止 claw 后台服务和心跳进程

```sh
x claw stop
```

- **使用**:

```sh
x claw service stop
```

### x claw service restart

重启 x claw 后台服务



::: tip 重启 x-claw-service 后台服务，并自动恢复所有已激活的 IM 连接。
如果没有已激活的 IM 聊天，重启后不会自动连接任何平台。

连接/断开 IM 请使用 `x claw connect <im>` / `x claw disconnect <im>`。
:::


- **例子**:

场景: 重启服务并恢复已激活的 IM 连接

```sh
x claw restart
```

场景: 修改配置后重启整个网关

```sh
x claw restart
```

- **使用**:

```sh
x claw service restart
```

### x claw service status

查看 x claw 服务状态



::: tip 默认输出为人类友好的分块文本格式，包含 Overview / Heartbeat / IM Connections / Cron Jobs。
需要机器可读数据时，使用 `x claw status --yaml`。
:::


- **例子**:

场景: 快速检查网关服务是否运行，以及各 IM 连接和 Agent 状态

```sh
x claw status
```

场景: 输出 YAML 格式供脚本解析

```sh
x claw status --yaml
```

- **使用**:

```sh
x claw service status [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yaml` | 输出机器可读的 YAML 格式（与原 x claw status 行为一致） |


### x claw service log

查看 x claw 服务日志



::: tip 日志包含所有 IM 平台的消息处理和心跳记录。
默认显示最近 50 条日志，并接入实时 tail。

支持多行日志条目（如 Agent 输出）。

默认会隐藏 `D|claw:` 的 debug 日志，使用 --debug 可显示全部。

心搏日志带有 [HB] 前缀，便于区分。
:::


- **例子**:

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

- **使用**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--since` |  | 只输出指定时间以来的日志 |
| `--last` |  | 只输出最近 N 个顶层日志条目 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--all` | 输出完整历史日志（默认只显示最近 50 条） |
| `--debug` | 显示 claw 模块的 debug 日志（默认隐藏） |


### x claw service install

注册 x claw 开机自启动



::: tip 注册前如果服务未运行，会先尝试启动服务。
注册后系统重启时会自动拉起 claw 后台服务。
:::


- **例子**:

示例: 注册 claw 开机自启动

```sh
x claw service install
```

示例: 部署后设置服务随系统启动

```sh
x claw service install
```

- **使用**:

```sh
x claw service install
```

### x claw service uninstall

移除 x claw 开机自启动



::: tip
卸载后服务不会随系统启动，但当前运行中的服务不会被停止。
:::


- **例子**:

示例: 移除 claw 开机自启动

```sh
x claw service uninstall
```

示例: 卸载前清理系统启动项

```sh
x claw service uninstall
```

- **使用**:

```sh
x claw service uninstall
```