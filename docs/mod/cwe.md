---
url: /mod/cwe.md
---
# x cwe

CWE 命令行接口，由 x-cmd 驱动，通过 curl 从 MITRE CWE 拉取数据。


::: tip
- 本地缓存无需 API key。数据直接来自公开的 MITRE CWE 目录。
- 首次调用会下载 `2000.csv.zip`（约 640 KB）并缓存到本地。
- 目录更新缓慢（30 天 TTL）；使用 `x cwe update` 强制刷新。
- 目录很大（969+ 条目）——使用 `x cwe fz` 交互浏览，或 `x cwe ls --tsv | grep <pattern>` 脚本化处理。
- 查看完整上游记录（描述、关联弱点、缓解措施、后果、观察示例），使用 `x cwe info CWE-NNN`。
:::


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cwe info](/mod/cwe/info.md) | 通过 id 查询一条或多条 CWE 完整记录（描述、关联弱点、缓解措施、后果等） |
| [x cwe ls](/mod/cwe/ls.md) | 流式输出所有已缓存的 CWE 行。TTY 自动进入 fzf；管道输出 TSV；若缓存超过 30 天则自动刷新。 |
| [x cwe fz](/mod/cwe/fz.md) | 对所有已缓存 CWE 的交互式 fzf 选择器 |
| [x cwe update](/mod/cwe/update.md) | 从 MITRE 刷新本地 CWE 缓存 |
| [x cwe data](/mod/cwe/data.md) | 管理本地 CWE 缓存；查询路径、状态、远程地址 |
| [x cwe --](/mod/cwe/--.md) | `x cwe info` 的简写：裸参数视为 CWE id |
