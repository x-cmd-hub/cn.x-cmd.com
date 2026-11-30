---
url: /mod/epoch/now.md
---
# x epoch now

检查时间戳距今是否在指定范围内（必须显式指定 --le 或 --ge）


::: tip
cron job 跑得太频繁？脚本里 `x epoch now --le 1m $(cat ts.txt)` 不在 1 分钟内就退出 1
:::

::: tip
整数 epoch 用秒精度；带小数的实数 epoch（如 1710000000.123）自动用毫秒精度，is 也能识别
:::


## 例子

示例: 校验该时间戳是否在 5 分钟内（典型 token 过期检查）

```sh
x epoch now --le 5m 1710000000
```

示例: 校验时间戳距今 10 分钟到 1 小时之间

```sh
x epoch now --le 1h --ge 10m 1710000000
```

示例: 校验用户缓存目录里时间戳的 30 天 TTL

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## 使用

```sh
x epoch now
```