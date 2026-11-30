---
url: /mod/osv/vuln.md
---
# x osv vuln

获取给定漏洞 ID 的漏洞信息

## 例子

获取 OSV-2020-111 的漏洞信息

```sh
x osv vuln OSV-2020-111
```

获取 OSV-2020-111 的漏洞信息并输出为 JSON 格式

```sh
x osv vuln --json OSV-2020-111
```

## 使用

```sh
x osv vuln [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 漏洞 ID |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yml` | 输出为 YAML 格式 |
| `--json` | 输出为 JSON 格式 |
