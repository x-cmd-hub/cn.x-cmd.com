---
url: /mod/scorecard.md
---
# x scorecard

OpenSSF Scorecard 是一个由开源安全基金会（Open Source Security Foundation，OpenSSF）开发的项目，它用于自动化评估开源项目的安全性和最佳实践遵从情况。

`x scorecard` 模块尝试将 scorecard.dev API 服务封装成更为简单的命令，以帮助开发者和用户更好的使用 scorecard 识别潜在的安全风险。


::: tip
运行 `x scorecard help` 可以获取 scorecard 命令的帮助
:::


## 例子

显示 github.com/ossf/scorecard 项目的 OpenSSF 记分卡

```sh
x scorecard info github.com/ossf/scorecard
```

查找 OpenSSF Scorecard 支持的开源项目

```sh
x scorecard search
```

打开 github.com/ossf/scorecard 项目的 OpenSSF 记分卡报告

```sh
x scorecard open github.com/ossf/scorecard
```

## 使用

```sh
x scorecard [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `scorecard` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x scorecard info](/mod/scorecard/info.md) | 显示开源软件的 OpenSSF 记分卡 |
| [x scorecard search](/mod/scorecard/search.md) | 查找 OpenSSF Scorecard 支持的开源项目 |
| [x scorecard open](/mod/scorecard/open.md) | 打开指定项目的 OpenSSF 记分卡报告 |
| [x scorecard update](/mod/scorecard/update.md) | 更新本地的 scorecard 索引数据 |
