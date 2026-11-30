---
url: /mod/osv/q.md
---
# x osv q

查询给定软件包和版本的漏洞

## 例子

查询指定版本软件的漏洞

```sh
x osv q -p jq -v 1.7.1
```

查询指定生态指定软件的漏洞

```sh
x osv q -p OSS-Fuzz,jq
```

查询指定 commit 的相关漏洞

```sh
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## 使用

```sh
x osv q|query [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-p`, `--pkg` |  | 指定软件包 |
| `-c`, `--commit` |  | 指定 commit |
| `-v`, `-version` |  | 指定版本 |
