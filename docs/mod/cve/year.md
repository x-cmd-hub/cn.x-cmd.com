---
url: /mod/cve/year.md
---
# x cve year

浏览指定年份发布的 CVE

## 例子

流式输出 2024 年发布的所有 CVE（原始 TSV）

```sh
x cve year --tsv 2024
```

仅显示 CVSS 评分 ≥ 9 的 CVE

```sh
x cve year --tsv 2024 --score 9
```

过滤 cve / ghsa / desc 中包含 chromium 的行（不区分大小写）

```sh
x cve year --tsv 2024 --grep chromium
```

一次输出三个年份

```sh
x cve year --tsv 2023 2024 2025
```

## 使用

```sh
x cve year
```