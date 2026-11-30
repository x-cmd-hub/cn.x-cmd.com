---
url: /mod/cve/recent.md
---
# x cve recent

查看最新发布的 CVE

## 例子

显示最近发布的 20 条 CVE（默认 N=20）

```sh
x cve recent
```

显示最近 100 条 CVE

```sh
x cve recent -n 100
```

以原始 TSV 输出，方便管道

```sh
x cve recent --tsv -n 50
```

## 使用

```sh
x cve recent
```