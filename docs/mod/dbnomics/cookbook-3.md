---
url: /mod/dbnomics/cookbook-3.md
---

# API key 都不需要，一行命令给你的 Agent 装上经济大脑

你在给 Agent 加经济数据分析能力。Agent 要能回答「美联储降息 50bp 对新兴市场汇率有什么影响」这种问题。

你需要一个经济数据源。几个常见选项：

- **Bloomberg API**：一年 2 万美元起步。数据最全，但小团队用不起。
- **FRED API**：免费，但要填表申请 key，审批等几天。数据以美国为主。
- **自己爬 IMF / BIS / ECB 网站**：每个平台格式不同，解析、清洗、对齐时间轴全要自己写。

都不理想。要么贵，要么慢，要么手写一堆胶水代码。

## DBnomics

x dbnomics 的思路不同。DBnomics 本身就是开放数据聚合平台，不设付费墙，不要求注册，不需要 API key——96 个数据平台、4.3 万个数据集全部开放访问。x dbnomics 在它上面包了一层 CLI，把找数据、拉数据、对齐时间轴这些工序压缩成一条命令。

对开发者来说，这意味着三件事。

### 不用管认证

没有 API key 要申请，没有 token 要刷新，没有注册表单要填。Agent 能跑 shell 就能拿到数据。

### 不用写胶水代码

输出直接是 CSV 或 JSON，不用解析各平台各自的响应格式。多条序列时间轴不同步？`align` 自动对齐，缺值自动填 null。不用自己写合并逻辑。

### Agent 可以自己探索数据

给 Agent 开放 `x dbnomics search` 和 `x dbnomics index ls`，它就能自己搜数据集、定位指标、拿到结果。不需要你预先枚举所有可用指标。

Bloomberg 太贵，FRED 太慢，自爬太累。x dbnomics 填补的正是这个缺口——一个不需要钥匙的经济数据层。

---

## 常见问题（FAQ）

### Q: 免费？数据质量有保障吗？

数据来自 IMF、BIS、ECB、World Bank 等官方机构，DBnomics 是全球最大的开放经济数据聚合平台之一，被学术界和金融机构广泛使用。x dbnomics 只做标准化和缓存，不修改原始数据。

### Q: 数据更新频率怎样？

取决于原始数据源。月度指标（CPI、就业）通常在发布后 1–2 天更新，年度指标在发布周期内更新。可用 `x dbnomics lastupdate` 查看最近更新。

### Q: 和直接用 DBnomics REST API 有什么区别？

x dbnomics 在 API 之上做了三层封装：

1. 别名系统——`bls.cpi` 替代 `BLS/cu/CUSR0000SA0`，Agent 更容易理解和记忆；
2. `align` 命令自动对齐多序列时间轴，不用自己写合并逻辑；
3. 内置 1 小时缓存，相同请求不重复调远程。

### Q: 怎么让 Agent 知道有哪些数据可以用？

简单版：把 `x dbnomics alias` 的输出放进 system prompt，Agent 看到完整别名列表就知道能查什么。进阶版：给 Agent 开放 `x dbnomics search` 和 `x dbnomics index ls`，让它自己按需探索。
