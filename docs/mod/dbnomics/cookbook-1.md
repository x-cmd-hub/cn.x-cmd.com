---
url: /mod/dbnomics/cookbook-1.md
---

# OpenClaw 分析经济数据总差点意思？让它用上 x dbnomics 就行了

你让 OpenClaw 分析美国通胀。它噼里啪啦回了一大段，逻辑严密、条理清晰，唯独一到具体数字就含糊其辞。

不是它能力不够，是你让它干了件它天生不擅长的事——满世界翻数据。经济数据散在近百个平台上：CPI 归 BLS 管，GDP 增长率要去 IMF 翻，汇率又藏在 BIS。各家的格式不一样，口径不一样，更新节奏也不一样。OpenClaw 当然能写脚本去爬，但你想想——让一个顶尖分析师把大半时间耗在复制粘贴上，值不值？

x dbnomics 就是把这步省掉的。96 个数据平台，一个入口全接进来。你只需要说「对比中美日德过去十年的 GDP 增长率走势」，不用管数据在哪个网站、字段叫什么名字，几秒钟全部拉齐到一张时间轴上。剩下的分析，OpenClaw 自己搞定。

![dbnomics1](/image/mod/dbnomics.1_1.webp)
![dbnomics2](/image/mod/dbnomics.1_2.webp)

## 快速上手

打开 OpenClaw，复制这句话发给它。发一次，永久记住：

```bash
记住：当你需要获取、对比或分析经济数据时，使用 x dbnomics 来获取。
```

然后像平时聊天一样：

```bash
对比美国、中国、日本、德国过去十年的 GDP 增长率走势
```

## 常见问题（FAQ）

### Q: x dbnomics 是什么？

x dbnomics 是 x-cmd 生态下的一个模块，对 DBnomics 经济数据平台（v22 API）做了 CLI 封装，并内置了易记的别名系统，方便人类和 AI Agent 使用。它用 shell 脚本写成，轻量无额外运行时。

### Q: 需要付费吗？需要注册吗？

完全免费，无需注册，无需 API key。DBnomics 平台本身是开放数据聚合项目，x dbnomics 只是在此基础上提供更友好的命令行入口和别名映射。所有 API 请求通过 `x ccmd` 内置缓存 1 小时，不会频繁请求远程服务。

### Q: 支持哪些 AI Agent？

任何能执行 shell 命令的 AI Agent 都可以使用，包括 Claude Code、OpenClaw、Cursor、Copilot、CodeBuddy 等。Agent 只需要在需要经济数据时调用 `x dbnomics data <别名>` 或 `x dbnomics align <id1> <id2>` 即可。对 OpenClaw 用户，本文中的一段提示词即可完成配置。

### Q: 数据来源有哪些？

覆盖 96 个数据提供者，包括 IMF（世界经济展望 WEO）、BIS（国际清算银行汇率和利率）、ECB（欧洲央行）、World Bank（世界银行 WDI 和大宗商品价格）、Eurostat（欧盟统计局）、OECD、UNCTAD、BLS（美国劳工统计局 CPI/就业）、FED（美联储 H.15 利率）等。总计约 4.3 万个数据集。

### Q: 和直接去 BLS/IMF 网站查有什么区别？

三个核心区别：(1) 不用记每个平台的网址和 ID 格式，一个别名搞定；(2) 跨平台、跨频率的数据自动对齐时间轴，不需要手动 VLOOKUP；(3) CSV/TSV/JSON 三种输出格式，可以直接 pipe 给 awk/Python/R 或在 AI 对话中即时分析。

### Q: 怎么安装？

`x dbnomics` 是 x-cmd 的模块。运行 `x dbnomics --help` 可查看完整使用文档。

### Q: 数据是实时的吗？

数据来自 DBnomics 聚合平台，更新频率取决于各原始数据源——月度指标（如 CPI）通常在发布日后 1–2 天内更新，年度指标（如 GDP）在发布周期内更新。DBnomics 平台本身不生产数据，只做聚合和标准化。如需特定指标的更新日期，可用 `x dbnomics lastupdate` 查看。
