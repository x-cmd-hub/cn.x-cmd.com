---
url: /mod/cve/info.md
---
# x cve info

通过 id 查询一条或多条 CVE 记录（本地精简缓存，仅快速字段）

## 例子

查询单条 CVE

```sh
x cve info --yml CVE-2024-0001
```

同时查询多条 CVE；年份文件并发下载

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

输出原始 TSV，方便管道

```sh
x cve info --tsv CVE-2024-0001
```

## 使用

```sh
x cve info
```