---
url: /mod/coincap.md
---
# x coincap

CoinCap 是一个提供 1,000 多种加密货币实时行情的平台。

该模块集成了 CoinCap API，将 CoinCap 丰富的数据源直接带入终端，为用户提供沉浸式的交互体验和灵活的数据查询能力，支持 JSON/CSV 输出，便于脚本开发与自动化分析。


::: tip
获取 CoinCap apikey: https://pro.coincap.io/dashboard
:::


## 例子

示例: 获取 CoinCap 平台加密货币实时行情

```sh
x coincap
```

示例: 以交互式 app 查看实时行情

```sh
x coincap --app
```

示例: 以 JSON 格式输出行情数据

```sh
x coincap --json
```

示例: 以 CSV 格式输出行情数据

```sh
x coincap --csv
```

示例: 交互式初始化 API 配置

```sh
x coincap init
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x coincap init](/mod/coincap/init.md) | 使用交互模式初始化配置 |
| [x coincap --cfg](/mod/coincap/--cfg.md) | 配置管理，可管理 apikey、请求默认代理等配置 |
| [x coincap --cur](/mod/coincap/--cur.md) | 当前会话默认值管理 |
