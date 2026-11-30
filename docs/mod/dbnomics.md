---
url: /mod/dbnomics.md
---
# x dbnomics

DBnomics 是全球最大的经济数据聚合平台之一，涵盖 IMF、世界银行、欧洲央行等机构的免费数据。

本模块是 x-cmd 对 DBnomics Web API (v22) 的轻量级 CLI 封装。


::: tip 无需认证即可使用，所有 API 请求通过 x ccmd 缓存 1 小时。
文档: https://api.db.nomics.world/v22
:::

::: tip 探索数据的推荐路径：
1. x dbnomics alias — 查看预置别名（us.cpi、bis.eur 等）
2. x dbnomics search &lt;关键词&gt; — 全文搜索数据集
3. x dbnomics provider — 浏览数据提供者
4. x dbnomics dataset &lt;provider&gt; — 浏览具体数据集
5. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — 列出序列
:::

::: tip 查找完整序列 ID 的路径:
1. x dbnomics provider — 找到 provider_code（如 IMF、BIS）
2. x dbnomics dataset &lt;provider&gt; — 找到 dataset_code（如 WEO:2024-10）
3. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — 找到 series_code

完整 ID 格式: provider_code/dataset_code/series_code
:::

::: tip
data 子命令只支持单序列。多序列对齐请用 align 子命令。
:::

::: tip IMF WEO 数据单位说明：persons 为百万人、us_dollars 为十亿美元、pcent_change 为百分比变化。
DBnomics API 不提供量级信息，具体量级以各数据源官方文档为准。
:::

::: tip IMF WEO 动态别名 — imf.&lt;国家代码&gt;.&lt;指标后缀&gt;
示例: imf.th.gdp（泰国GDP）、imf.kr.cpi（韩国CPI）、imf.cn.gdp.growth（中国GDP增长率）

查询国家代码: x dbnomics code region2

查询指标后缀: x dbnomics code weoseries
:::

::: tip IMF WEO 经济联盟别名 — imf.&lt;联盟代码&gt;.&lt;指标后缀&gt;
示例: imf.eu.gdp（欧盟GDP）、imf.g7.gdp.growth（G7增长率）、imf.asean.ppp（东盟PPP）

联盟代码: eu(欧盟)、euro(欧元区)、g7、asean、world、advanced、emerging、latam、mideast、devasia、africa、deveur

查询完整列表: x dbnomics code weoagg
:::

::: tip BIS 汇率动态别名 — bis.&lt;货币代码&gt;（月度兑 USD 汇率）
示例: bis.eur（欧元）、bis.cny（人民币）、bis.jpy（日元）

查询货币代码: x dbnomics code currency
:::

::: tip BIS 央行利率动态别名 — bis.rate.&lt;国家代码&gt;（月度政策利率）
示例: bis.rate.us（美联储）、bis.rate.eu（ECB）、bis.rate.jp（日本央行）

查询国家代码: x dbnomics code cbpol
:::

::: tip 预置别名（bls.cpi、fed.10y、wb.gold 等）由 x dbnomics alias 管理。
不含 / 的 ID 先匹配动态别名，再查预置 alias 表。
:::

::: tip gov.* 指标区分绝对值与占比：gov.revenue 为本国货币总量，gov.revenue.gdp 为占 GDP%。
ppp.share 为该国占世界 GDP 的百分比（PPP 基础）。
:::


## 例子

获取中国 GDP 增长率（IMF WEO 年度）

```sh
x dbnomics data imf.cn.gdp.growth
```

获取美国 PPP GDP（购买力平价）

```sh
x dbnomics data imf.us.ppp
```

获取美国政府债务率（% GDP）

```sh
x dbnomics data imf.us.gov.debt.gdp
```

获取美国政府收入占 GDP 比重

```sh
x dbnomics data imf.us.gov.revenue.gdp
```

获取美国核心通胀率（剔除食品能源）

```sh
x dbnomics data imf.us.core.inflation
```

获取美国产出缺口（% 潜在 GDP）

```sh
x dbnomics data imf.us.output.gap
```

获取日本就业人口（百万）

```sh
x dbnomics data imf.jp.employment
```

获取韩国国民储蓄率（% GDP）

```sh
x dbnomics data imf.kr.savings
```

获取德国经常账户余额（% GDP）

```sh
x dbnomics data imf.de.ca
```

获取中国占世界 GDP 比重（PPP 基础）

```sh
x dbnomics data imf.cn.ppp.share
```

获取美国 GDP 平减指数

```sh
x dbnomics data imf.us.gdp.deflator
```

获取日本政府净债务率（% GDP）

```sh
x dbnomics data imf.jp.gov.net.debt.gdp
```

获取欧盟 GDP 增长率

```sh
x dbnomics data imf.eu.gdp.growth
```

获取 G7 通胀率

```sh
x dbnomics data imf.g7.inflation
```

获取美国 CPI（BLS 月度）

```sh
x dbnomics data bls.cpi
```

获取 EUR/USD 汇率

```sh
x dbnomics data bis.eur
```

获取美联储政策利率

```sh
x dbnomics data bis.rate.us
```

获取黄金价格（WB 年度）

```sh
x dbnomics data wb.gold
```

对比美/德/日 CPI（IMF WEO 年度）

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

对比美国财政收支与净借贷（占 GDP%）

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp imf.us.gov.net.lending.gdp
```

对比美国国债收益率曲线

```sh
x dbnomics align fed.10y fed.2y fed.3m
```

对比中/美/日 PPP GDP（购买力平价）

```sh
x dbnomics align imf.cn.ppp imf.us.ppp imf.jp.ppp
```

查看所有预置别名

```sh
x dbnomics alias
```

查看所有 IMF WEO 指标后缀

```sh
x dbnomics code weoseries
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x dbnomics provider](/mod/dbnomics/provider.md) | 查询数据提供者 |
| [x dbnomics dataset](/mod/dbnomics/dataset.md) | 查询数据集 |
| [x dbnomics series](/mod/dbnomics/series.md) | 查询时间序列 |
| [x dbnomics search](/mod/dbnomics/search.md) | 全文搜索数据集 |
| [x dbnomics lastupdate](/mod/dbnomics/lastupdate.md) | 列出最近更新的数据集和提供者 |
| [x dbnomics index](/mod/dbnomics/index.md) | 生成和查询本地数据集索引 |
| [x dbnomics alias](/mod/dbnomics/alias.md) | 查看预置指标别名映射表 |
| [x dbnomics data](/mod/dbnomics/data.md) | 直接获取单条时间序列的观测数据 |
| [x dbnomics align](/mod/dbnomics/align.md) | 获取多条时间序列并对齐到统一时间轴 |
| [x dbnomics code](/mod/dbnomics/code.md) | 查看代码参考表，用于构建动态别名。详情: x dbnomics code --help |
