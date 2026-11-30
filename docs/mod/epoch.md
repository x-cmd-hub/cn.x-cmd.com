---
url: /mod/epoch.md
---
# x epoch

获取 / 计算 / 检查 Unix 时间戳；支持秒 / 毫秒 / 差值 / 范围 / 文件 store


::: tip
脚本计时：开头 `start=$(x epoch ms)`，结尾 `x epoch minus "$start"`，再加 -H 出 1h30m 格式
:::

::: tip
token 或缓存快过期了？用 `x epoch now --le 5m <ts>` 判断，或 `x epoch store is --le 5m <key>` 判断 store 文件
:::

::: tip
多个脚本共享同一份缓存/锁文件？放 store 里：默认 $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt;，用 --store 改目录
:::

::: tip
`_` 结尾的子命令（get_/ms_/real_/real3_/now_/minus_/read_）是静默变体：把结果写入 x_，便于在脚本里继续处理
:::


## 例子

示例: 当前秒级时间戳

```sh
x epoch get
```

示例: 当前毫秒精度时间戳（带小数）

```sh
x epoch real
```

示例: 该时间戳距今的秒数

```sh
x epoch minus 1710000000
```

示例: 标记 build 产物的写入时间

```sh
x epoch store write build-artifacts
```

场景: 校验 token 是否在 10 分钟到 1 小时之间（防快过期）

```sh
x epoch now --le 1h --ge 10m 1710000000
```

场景: 校验用户缓存目录里的时间戳是否在 5 分钟内

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

场景: 标记软件包元数据 + 7 天 TTL 完整流程

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

场景: 用户缓存目录的时间戳 + 1 天 TTL 检查

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x epoch get](/mod/epoch/get.md) | 获取当前 Unix 时间戳（秒整数） |
| [x epoch ms](/mod/epoch/ms.md) | 获取当前 Unix 时间戳（毫秒整数，如 1710000000123） |
| [x epoch real](/mod/epoch/real.md) | 获取当前 Unix 时间戳（秒 + 毫秒小数，如 1710000000.123） |
| [x epoch day](/mod/epoch/day.md) | 获取当前整数日序号（epoch/86400，同一日内多次调用结果一致） |
| [x epoch river](/mod/epoch/river.md) | 时间之河上的几个坐标 |
| [x epoch minus](/mod/epoch/minus.md) | 计算时间戳差值，支持人类可读格式输出 |
| [x epoch now](/mod/epoch/now.md) | 检查时间戳距今是否在指定范围内（必须显式指定 --le 或 --ge） |
| [x epoch store](/mod/epoch/store.md) | 基于 store 目录的 epoch 文件操作（write / read / is / rm），支持 --store/--fp 路径覆盖 |
