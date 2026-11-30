---
url: /mod/cwe/info.md
---
# x cwe info

通过 id 查询一条或多条 CWE 完整记录（描述、关联弱点、缓解措施、后果等）

## 例子

以 YAML 块输出 CWE-79（XSS）的完整记录

```sh
x cwe info CWE-79
```

裸 id 形式（`CWE-` 前缀可选）

```sh
x cwe info 79
```

一次查询多个 CWE id

```sh
x cwe info CWE-79 CWE-89 CWE-1004
```

每个 id 输出一个 JSON 行

```sh
x cwe info CWE-79 --json
```

仅输出标准 id（适合管道）

```sh
x cwe info CWE-79 --raw
```

## 使用

```sh
x cwe info
```