---
url: /mod/cve.md
---
# x cve

CVE 命令行接口，由 x-cmd 驱动，通过 curl 从 x-cmd/cve 获取 CVE 索引。


::: tip x cve                          # 浏览 / fzf 所有缓存的 CVE（最新优先）
- **最常用的 4 个命令：**
  ```sh
  x cve info CVE-2024-0001       # 按 id 查询（或 `x cve 2024-0001`）
  x cve detail CVE-2024-0001     # 拉取完整上游记录（受影响产品、CWE、参考、ADP）
  x shodan cve CVE-2024-0001     # 用 Shodan 补充：EPSS、KEV、漏洞利用、厂商公告
  ```

  详见 &lt;https://x-cmd.com/mod/cve&gt; 与 &lt;https://x-cmd.com/mod/shodan/cve&gt;。
- 无需 API key、无需 sudo、无需后台服务。`x cve` 是轻量 shell 模块，数据来自 `github.com/x-cmd/cve/releases/download/data/` 每日发布的 xz 压缩 TSV。
- **`x shodan cve` 值得多一跳**——Shodan 聚合的 EPSS、KEV 列表、漏洞利用文章、厂商公告是上游 CVE 记录本身没有的，对于"这个漏洞是否可利用、谁受影响、补丁是什么"特别有用。
- 第二次起即命中缓存：当年 1 天刷新一次，老年份 180 天不再拉取。
- 简写：`x cve 2026` 等价于 `x cve year --tsv 2026`；`x cve 2026-9999` 等价于 `x cve info CVE-2026-9999`。
- 查看完整上游记录（受影响产品、CWE、参考、时间线、ADP），使用 `x cve detail CVE-YYYY-NNNN`。
:::


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cve info](/mod/cve/info.md) | 通过 id 查询一条或多条 CVE 记录（本地精简缓存，仅快速字段） |
| [x cve detail](/mod/cve/detail.md) | 从 CVEProject/cvelistV5 拉取完整的原始记录（受影响产品、CWE、参考链接、指标、时间线、ADP） |
| [x cve year](/mod/cve/year.md) | 浏览指定年份发布的 CVE |
| [x cve recent](/mod/cve/recent.md) | 查看最新发布的 CVE |
| [x cve ls](/mod/cve/ls.md) | 流式输出所有已缓存的 CVE 行。TTY 自动进入 fzf；管道输出 TSV；若今年/去年文件超过 1 小时则自动刷新。 |
| [x cve fz](/mod/cve/fz.md) | 对所有已缓存 CVE 的交互式 fzf 选择器 |
| [x cve update](/mod/cve/update.md) | 刷新本地 CVE 缓存（清单与全部年份文件） |
| [x cve data](/mod/cve/data.md) | 管理本地 CVE 缓存；查询路径、状态、远程地址 |
| [x cve repo](/mod/cve/repo.md) | 管理 CVEProject/cvelistV5 的完整本地克隆（旧接口） |
| [x cve --](/mod/cve/--.md) | `x cve info` 的简写：裸参数视为 CVE id |
