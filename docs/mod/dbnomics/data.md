---
url: /mod/dbnomics/data.md
---
# x dbnomics data

直接获取单条时间序列的观测数据


::: tip
只支持单序列。多序列请用 align 子命令。
:::

::: tip
不带格式选项时，交互终端下以 csv app 浏览，管道或重定向则以 TSV 输出。
:::

::: tip
支持别名: 不含 / 的 ID 先匹配动态别名，再查预置 alias 表。详见 x dbnomics --help
:::


## 例子

获取中国 GDP 增长率，交互终端以 csv app 浏览，管道则以 TSV 输出

```sh
x dbnomics data imf.cn.gdp.growth
```

CSV 格式: 美国GDP，适合数据库导入、表格软件或脚本处理

```sh
x dbnomics data --csv imf.us.gdp
```

TSV 格式: 泰国GDP增长率，适合管道和 awk/grep 处理

```sh
x dbnomics data --tsv imf.th.gdp.growth
```

JSON 格式: 印度人均GDP，返回完整 API 响应，适合程序处理

```sh
x dbnomics data --json imf.in.gdp.pc
```

[IMF] 韩国失业率

```sh
x dbnomics data imf.kr.unemployment
```

[IMF] 日本通胀率

```sh
x dbnomics data imf.jp.inflation
```

[IMF] 美国核心通胀率（剔除食品能源）

```sh
x dbnomics data imf.us.core.inflation
```

[IMF] 美国产出缺口

```sh
x dbnomics data imf.us.output.gap
```

[IMF] 美国政府债务率（% GDP）

```sh
x dbnomics data imf.us.gov.debt.gdp
```

[IMF] 日本政府收入占 GDP%

```sh
x dbnomics data imf.jp.gov.revenue.gdp
```

[IMF] 德国政府支出占 GDP%

```sh
x dbnomics data imf.de.gov.expenditure.gdp
```

[IMF] 美国政府净借贷占 GDP%

```sh
x dbnomics data imf.us.gov.net.lending.gdp
```

[IMF] 美国就业人口（百万）

```sh
x dbnomics data imf.us.employment
```

[IMF] 中国人口（百万）

```sh
x dbnomics data imf.cn.population
```

[IMF] 日本国民储蓄率（% GDP）

```sh
x dbnomics data imf.jp.savings
```

[IMF] 韩国投资率（% GDP）

```sh
x dbnomics data imf.kr.investment
```

[IMF] 德国经常账户余额（% GDP）

```sh
x dbnomics data imf.de.ca
```

[IMF] 美国出口增长率

```sh
x dbnomics data imf.us.exports
```

[IMF] 中国进口增长率

```sh
x dbnomics data imf.cn.imports
```

[IMF] 美国商品出口增长率

```sh
x dbnomics data imf.us.goods.exports
```

[IMF] 美国 GDP 平减指数

```sh
x dbnomics data imf.us.gdp.deflator
```

[IMF] 中国占世界 GDP 比重（PPP）

```sh
x dbnomics data imf.cn.ppp.share
```

[IMF] 美国实际人均 PPP GDP（2017 国际元）

```sh
x dbnomics data imf.us.ppp.pc.real
```

[IMF] 美国政府净债务率（% GDP）

```sh
x dbnomics data imf.us.gov.net.debt.gdp
```

[IMF] 美国政府财政余额（% GDP）

```sh
x dbnomics data imf.us.gov.balance.gdp
```

[IMF] 美国核心 CPI 指数（水平值）

```sh
x dbnomics data imf.us.cpi.core
```

[BIS汇率] EUR/USD 汇率

```sh
x dbnomics data bis.eur
```

[BIS汇率] CNY/USD 汇率

```sh
x dbnomics data bis.cny
```

[BIS利率] 美联储政策利率

```sh
x dbnomics data bis.rate.us
```

[BIS利率] ECB 政策利率

```sh
x dbnomics data bis.rate.eu
```

[BIS利率] 日本央行政策利率

```sh
x dbnomics data bis.rate.jp
```

[BLS] 美国 CPI 月度

```sh
x dbnomics data bls.cpi
```

[BLS] 美国失业率月度

```sh
x dbnomics data bls.unemployment
```

[BLS] 美国非农就业月度

```sh
x dbnomics data bls.payrolls
```

[FED] 美国 10 年期国债收益率

```sh
x dbnomics data fed.10y
```

[FED] 美国 2 年期国债收益率

```sh
x dbnomics data fed.2y
```

[WB] 黄金价格年度

```sh
x dbnomics data wb.gold
```

[WB] 原油价格年度

```sh
x dbnomics data wb.oil
```

[WB] 铜价格年度

```sh
x dbnomics data wb.copper
```

[完整ID] 韩国 GDP

```sh
x dbnomics data IMF/WEO:2024-10/KOR.NGDPD.us_dollars
```

## 使用

```sh
x dbnomics data [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 序列 ID 或别名（单序列） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--csv` | CSV 格式输出 |
| `--tsv` | TSV 格式输出 |
| `--json` | JSON 格式输出 |
| `--raw` | 原始 API JSON 响应 |
| `--limit` | 返回观测值数量 |
| `--offset` | 跳过的观测值数量 |
