---
url: /mod/cve/detail.md
---
# x cve detail

从 CVEProject/cvelistV5 拉取完整的原始记录（受影响产品、CWE、参考链接、指标、时间线、ADP）

## 例子

拉取完整上游记录 — yml 块：元数据、描述、受影响范围、CWE、CVSS、参考、时间线、ADP

```sh
x cve detail --yml CVE-2024-0001
```

流式输出上游原始 JSON

```sh
x cve detail --json CVE-2024-0001
```

每个受影响产品/版本一条 TSV 行

```sh
x cve detail --tsv CVE-2024-0001
```

一次调用拉取多条记录

```sh
x cve detail CVE-2024-0001 CVE-2026-9999
```

## 使用

```sh
x cve detail
```