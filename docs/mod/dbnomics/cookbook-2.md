---
url: /mod/dbnomics/cookbook-2.md
---

# x dbnomics：把找数据整理数据的活，压缩成一行命令

你想搞清楚美国通胀到底降了没、就业是不是在走弱。需要四个数据：CPI、失业率、职位空缺、10 年期国债。

四个数据在四个地方，四种格式，有的月度有的年度，Excel 里 VLOOKUP 手工对齐。光是准备数据就要半小时以上。

x dbnomics 用一个 `align` 命令一次解决，并且自动对齐时间轴，不同频率自动补齐缺失值。以前 40 分钟整理数据，现在 30 秒。

## 快速上手

```bash
# 查单个指标
x dbnomics data bls.cpi --csv

# 多指标对齐
x dbnomics align --csv bls.cpi bls.unemployment fed.10y bis.eur

# 写进文件
x dbnomics align --csv bls.cpi bls.unemployment fed.10y > 周报.csv
```

---

## 常见问题（FAQ）

### Q: align 和 data 有什么区别？

`data` 用于获取单条序列。`align` 用于同时获取多条序列并自动对齐时间轴——不同数据源的时间粒度（月度、季度、年度）不同时，服务端自动统一并补齐缺失值。比较分析场景直接用 `align`。

### Q: 不同网站的数据，频率不一样怎么办？

align 自动处理。比如 BLS CPI 是月度，WB 黄金价格是年度，对齐后统一到月度，年度数据对应的其余月份自动填 null。

### Q: 有哪些现成的别名可以用？

通胀（`bls.cpi`、`imf.us.inflation`）、增长（`imf.cn.gdp.growth`）、就业（`bls.unemployment`、`bls.payrolls`）、利率（`fed.10y`、`bis.rate.us`）、汇率（`bis.eur`、`bis.cny`）、大宗（`wb.gold`、`wb.oil`）、财政（`imf.us.gov.debt.gdp`）。完整列表运行 `x dbnomics alias` 查看。

### Q: 可以定时自动跑吗？

可以。把 align 命令写进 crontab 定时执行，结果写入固定路径，配合 Excel 或 Python 脚本自动生成图表。

### Q: 怎么找到我需要的数据？

`x dbnomics search "GDP"` 全文搜索 → `x dbnomics dataset ECB` 浏览数据集 → `x dbnomics series ECB MIR` 查看具体序列 → 找到确认可用的 ID 后加入脚本。
