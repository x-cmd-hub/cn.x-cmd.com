---
url: /mod/coin.md
---
# x coin

通过 CoinPaprika 公开 API 查看市值排名前 100 的加密货币行情


::: tip 行情数据来自 CoinPaprika 公开 API (无需密钥)。
结果缓存 60 秒, 远低于免费档速率限制。
:::


## 例子

示例: 查看市值前 100 的加密货币行情

```sh
x coin
```

示例: 以交互式 app 查看行情

```sh
x coin --app
```

示例: 以 CSV 格式输出行情

```sh
x coin --csv
```

示例: 以 JSON 格式输出行情

```sh
x coin --json
```
## 介绍



coin 模块是由 x-cmd 团队基于 CoinCap API 使用 Shell 与 AWK 封装 CoinCap CLI 模块，旨在以轻便高效的方式获取 CoinCap 平台的实时信息。



## 主要特点
- 作为 x-cmd 的模块之一，coin 模块提供开箱即用的完整功能以及友好的命令行补全。
- coin 模块在命令设计遵循 x-cmd CLI 的设计理念，从而保持与其它 x-cmd CLI 的使用一致性。
- 使用 x-cmd 的 TUI 体系，提供一致且易用的命令行交互界面。
- 结合 x-cmd 的 jo 模块 ，对返回的信息进行筛选整合后，转换成可读性更好的呈现方式，提升用户体验。

## 使用

```sh
x coin
```