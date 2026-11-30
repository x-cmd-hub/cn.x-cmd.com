---
url: /mod/install/--report.md
---
# x install --report

渲染软件的最新项目评分卡（流行度、最近活动、scorecard）


::: tip 通过 x-cmd-install-stat 拉取 latest.card.yml，缓存 1 天，避免 fzf 预览反复访问网络。
同时也是 fzf 选单右侧预览窗格的内容。
:::


## 例子

渲染 jq 的最新项目评分卡

```sh
x install --report jq
```

输出 jq 的原始卡片 YAML

```sh
x install --report --yml jq
```

## 使用

```sh
x install --report [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要查询的软件名 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yml` | 输出原始 YAML 而非渲染后的卡片 |
