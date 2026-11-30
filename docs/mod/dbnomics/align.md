---
url: /mod/dbnomics/align.md
---
# x dbnomics align

获取多条时间序列并对齐到统一时间轴


::: tip
不带格式选项时，交互终端下以 csv app 浏览，管道或重定向则以 TSV 输出。
:::

::: tip
内部使用 JSON API (align_periods=1) 实现真正对齐，缺失值填充 null。
:::

::: tip
建议同 provider 同频率的序列一起对齐，避免大量 null。
:::

::: tip
别名和完整 ID 的查找方式详见 x dbnomics --help
:::


## 例子

对比美/德/日 CPI，交互终端以 csv app 浏览，管道则以 TSV 输出

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

CSV 格式: 对比美/中 GDP，适合数据库导入、表格软件或脚本处理

```sh
x dbnomics align --csv imf.us.gdp imf.cn.gdp
```

TSV 格式: 对比美国国债收益率曲线，适合管道和 awk/grep 处理

```sh
x dbnomics align --tsv fed.10y fed.2y fed.3m
```

JSON 格式: 对比美/中/德 CPI，返回完整 API 响应，适合程序处理

```sh
x dbnomics align --json imf.us.cpi imf.cn.cpi imf.de.cpi
```

对比美国 CPI 与 PPI（BLS 月度）

```sh
x dbnomics align bls.cpi bls.ppi
```

对比中/德/日 GDP 增长率（IMF 年度）

```sh
x dbnomics align imf.cn.gdp.growth imf.de.gdp.growth imf.jp.gdp.growth
```

对比中/印/越 GDP 增长率（新兴亚洲）

```sh
x dbnomics align imf.cn.gdp.growth imf.in.gdp.growth imf.vn.gdp.growth
```

对比美国政府收支占 GDP%

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

对比美/日/德政府债务率（% GDP）

```sh
x dbnomics align imf.us.gov.debt.gdp imf.jp.gov.debt.gdp imf.de.gov.debt.gdp
```

对比美/中/印 PPP GDP（购买力平价）

```sh
x dbnomics align imf.us.ppp imf.cn.ppp imf.in.ppp
```

对比美/新/韩 人均 PPP GDP

```sh
x dbnomics align imf.us.ppp.pc imf.sg.ppp.pc imf.kr.ppp.pc
```

对比美联储/ECB/日本央行政策利率

```sh
x dbnomics align bis.rate.us bis.rate.eu bis.rate.jp
```

对比美/德/法失业率

```sh
x dbnomics align imf.us.unemployment imf.de.unemployment imf.fr.unemployment
```

对比美/日/德国民储蓄率

```sh
x dbnomics align imf.us.savings imf.jp.savings imf.de.savings
```

对比美/德核心通胀率

```sh
x dbnomics align imf.us.core.inflation imf.de.core.inflation
```

对比美/德/日经常账户余额（% GDP）

```sh
x dbnomics align imf.us.ca imf.de.ca imf.jp.ca
```

对比美/中/印占世界 GDP 比重（PPP）

```sh
x dbnomics align imf.us.ppp.share imf.cn.ppp.share imf.in.ppp.share
```

对比美国政府总债务 vs 净债务（% GDP）

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.net.debt.gdp
```

对比美国商品进出口增长率

```sh
x dbnomics align imf.us.goods.exports imf.us.goods.imports
```

对比 EUR/CNY/JPY 汇率走势

```sh
x dbnomics align bis.eur bis.cny bis.jpy
```

对比黄金/原油/铜价格走势

```sh
x dbnomics align wb.gold wb.oil wb.copper
```

对比欧盟/美国/东盟 GDP 增长率

```sh
x dbnomics align imf.eu.gdp.growth imf.us.gdp.growth imf.asean.gdp.growth
```

对比发达/新兴经济体通胀率

```sh
x dbnomics align imf.advanced.inflation imf.emerging.inflation
```

对比欧盟/美国/欧元区失业率

```sh
x dbnomics align imf.eu.unemployment imf.us.unemployment imf.euro.unemployment
```

菲利普斯曲线: 美国通胀率 vs 失业率

```sh
x dbnomics align imf.us.inflation imf.us.unemployment
```

奥肯定律: 美国 GDP 增长率 vs 失业率

```sh
x dbnomics align imf.us.gdp.growth imf.us.unemployment
```

金砖国家: 中/巴/印/俄 GDP 增长率对比

```sh
x dbnomics align imf.cn.gdp.growth imf.br.gdp.growth imf.in.gdp.growth imf.ru.gdp.growth
```

贝弗里奇曲线: 美国失业率 vs 职位空缺数

```sh
x dbnomics align bls.unemployment bls.jolts
```

财政可持续: 美国债务/收入/支出占 GDP%

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

主权债务: 欧元区意/希/西/德政府债务率

```sh
x dbnomics align imf.it.gov.debt.gdp imf.gr.gov.debt.gdp imf.es.gov.debt.gdp imf.de.gov.debt.gdp
```

储蓄投资缺口: 美国储蓄率 vs 投资率（% GDP）

```sh
x dbnomics align imf.us.savings imf.us.investment
```

贸易动态: 美国出口 vs 进口增长率

```sh
x dbnomics align imf.us.exports imf.us.imports
```

出口竞争力: 德/中/日出口增长率对比

```sh
x dbnomics align imf.de.exports imf.cn.exports imf.jp.exports
```

投资驱动增长: 韩国 GDP 增长 vs 投资率

```sh
x dbnomics align imf.kr.gdp.growth imf.kr.investment
```

期限溢价: 美国 10 年期 vs 30 年期国债利差

```sh
x dbnomics align fed.10y fed.30y
```

全球经济格局: 中/美/欧/日占世界 GDP 比重（IMF PPP）

```sh
x dbnomics align imf.cn.ppp.share imf.us.ppp.share imf.eu.ppp.share imf.jp.ppp.share
```

跨大西洋劳动力市场: 美/英/法失业率

```sh
x dbnomics align imf.us.unemployment imf.uk.unemployment imf.fr.unemployment
```

全球失衡: 美/中/德/日经常账户余额

```sh
x dbnomics align imf.us.ca imf.cn.ca imf.de.ca imf.jp.ca
```

贵金属: 黄金 vs 白银价格走势

```sh
x dbnomics align wb.gold wb.silver
```

大宗商品周期: 原油 vs 铜价格走势

```sh
x dbnomics align wb.oil wb.copper
```

美国 vs 全球: GDP 增长率对比

```sh
x dbnomics align imf.us.gdp.growth imf.world.gdp.growth
```

新兴市场通胀: 拉美/中东/非洲对比

```sh
x dbnomics align imf.latam.inflation imf.mideast.inflation imf.africa.inflation
```

支出法GDP: 德国居民消费/固定资本形成/出口/进口，CSV 格式适合表格软件（Eurostat年度）

```sh
x dbnomics align --csv "Eurostat/nama_10_gdp/A.CLV05_MEUR.P3.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P51G.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P6.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.B1G.DE"
```

产出法GDP: 德国各行业增加值，CSV 格式适合表格软件（农业/工业/建筑/服务等，Eurostat年度）

```sh
x dbnomics align --csv "Eurostat/nama_10_a10/A.CLV05_MEUR.A.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.B-E.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.F.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.G-I.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.J.B1G.DE"
```

支出法GDP: 美国GDP与消费，CSV 格式适合表格软件（OECD年度，美元）

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

支出法GDP: 中国GDP与消费，CSV 格式适合表格软件（OECD年度，人民币）

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

支出法GDP: 中国消费/投资/出口/进口占GDP%，CSV 格式适合表格软件（UNCTAD年度）

```sh
x dbnomics align --csv gdp=unctad.cn.gdp consumption=unctad.cn.consumption investment=unctad.cn.investment exports=unctad.cn.exports imports=unctad.cn.imports
```

支出法GDP: 日本消费/投资/出口/进口占GDP%，CSV 格式适合表格软件（UNCTAD年度）

```sh
x dbnomics align --csv gdp=unctad.jp.gdp consumption=unctad.jp.consumption investment=unctad.jp.investment exports=unctad.jp.exports imports=unctad.jp.imports
```

支出法GDP: 欧洲消费/投资/出口/进口占GDP%，CSV 格式适合表格软件（UNCTAD年度）

```sh
x dbnomics align --csv gdp=unctad.eu.gdp consumption=unctad.eu.consumption investment=unctad.eu.investment exports=unctad.eu.exports imports=unctad.eu.imports
```

支出法GDP: 美国消费/投资/出口/进口占GDP%，CSV 格式适合表格软件（UNCTAD年度）

```sh
x dbnomics align --csv gdp=unctad.us.gdp consumption=unctad.us.consumption investment=unctad.us.investment exports=unctad.us.exports imports=unctad.us.imports
```

产出法GDP: 中国采矿/服务/农业/其他占GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.cn.gdp mining=unctad.cn.mining services=unctad.cn.services agriculture=unctad.cn.agri other=unctad.cn.other total=unctad.cn.total-va
```

产出法GDP: 法国制造/服务/农业/其他占GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.fr.gdp manufacturing=unctad.fr.manufacturing services=unctad.fr.services agriculture=unctad.fr.agri other=unctad.fr.other total=unctad.fr.total-va
```

产出法GDP: 美国制造/服务/农业/其他占GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.us.gdp manufacturing=unctad.us.manufacturing services=unctad.us.services agriculture=unctad.us.agri other=unctad.us.other total=unctad.us.total-va
```

产出法GDP: 日本制造/服务/农业/其他占GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.jp.gdp manufacturing=unctad.jp.manufacturing services=unctad.jp.services agriculture=unctad.jp.agri other=unctad.jp.other total=unctad.jp.total-va
```

产出法GDP: 德国制造/服务/农业/其他占GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.de.gdp manufacturing=unctad.de.manufacturing services=unctad.de.services agriculture=unctad.de.agri other=unctad.de.other total=unctad.de.total-va
```

## 使用

```sh
x dbnomics align [FLAGS] <#1> <#2> <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 第一个序列 ID 或别名 |
| `#2` | 第二个序列 ID 或别名 |
| `#n` | 更多序列 ID 或别名（建议同 provider 同频率） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--csv` | CSV 格式输出（默认） |
| `--tsv` | TSV 格式输出 |
| `--json` | JSON 格式输出 |
| `--raw` | 原始 API JSON 响应 |
| `--limit` | 返回观测值数量 |
| `--offset` | 跳过的观测值数量 |
