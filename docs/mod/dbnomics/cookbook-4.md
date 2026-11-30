---
url: /mod/dbnomics/cookbook-4.md
---

# Codex 获取 IMF WEO 数据，课程论文图表直接生成

写经济学论文经常需要 IMF 的 WEO 数据做图表。过去得翻遍 IMF 官网找数据集、注册账号、下载 CSV、再用 Python 或 Excel 画图。光找到对的数据集就得花半天。

现在跟 Codex 说一句话，Codex 通过 `x dbnomics` 直接搞定。

## 快速上手

```bash
用 x dbnomics 帮我找 IMF WEO 美国 GDP 增速数据，我需要做一个时间序列图表用于课程论文
```

Codex 会通过别名 `imf.us.gdp` 直接定位到 IMF WEO 美国 GDP 增速数据，生成一张符合学术规范的时间序列折线图，并输出 CSV 格式文件供你导入 Stata、R 或 Python 进行进一步分析。

## 常见问题

### Q: IMF WEO 动态别名怎么用？

格式为 `imf.<国家代码>.<指标后缀>`：

- `imf.us.gdp` — 美国 GDP（美元）
- `imf.us.gdp.growth` — 美国 GDP 增速（百分比变化）
- `imf.us.gdp.ppp` — 美国 PPP GDP
- `imf.cn.gdp.growth` — 中国 GDP 增速

查询所有指标后缀：`x dbnomics code weoseries`

常用指标后缀：
- `gdp` — GDP（美元）
- `gdp.growth` — GDP 增速（%）
- `cpi` — CPI
- `inflation` — 通胀率
- `unemployment` — 失业率

### Q: 生成的图表符合学术规范吗？

符合。图表会包含轴标签、图例、数据来源标注。告诉 Codex "用于课程论文"，Codex 会按照学术标准生成。IMF WEO 数据单位说明：persons（百万人）、us_dollars（十亿美元）、pcent_change（百分比变化）。

### Q: 数据可以导入哪些统计软件？

CSV 文件可直接导入：
- Stata: `insheet using "data.csv"`
- R: `read.csv("data.csv")`
- Python: `pandas.read_csv("data.csv")`
- Excel: 直接打开

### Q: 论文引用怎么写？

建议引用格式："数据来源：国际货币基金组织（IMF），世界经济展望（WEO）数据库，通过 DBnomics 平台获取。" Codex 生成的数据文件会包含完整来源信息。

### Q: 需要多国数据做面板分析怎么办？

告诉 Codex "我需要中国、印度、巴西、俄罗斯、南非从 2000 年到 2023 年的 GDP 增速数据用于面板回归"，Codex 会拉取并输出面板格式数据。

