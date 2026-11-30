---
url: /mod/osv.md
---
# x osv

osv 模块是 OSV（Open Source Vulnerabilities） 项目的 CLI，主要用于获取开源漏洞信息和集成漏洞扫描工具，以帮助开发者和用户更好地应对软件的安全问题。

OSV 是一个由 Google 发起的开源项目，旨在提供一个统一和易于访问的开源软件漏洞数据库。其官网为 https://osv.dev 。

## 例子

获取给定漏洞 ID 的漏洞信息 ( osv-*, cve-* 之类的格式，大小写不敏感. )

```sh
x osv osv-2020-111
```

扫描系统安装的软件包或本地项目的依赖并生成统一的 SARIF 报告

```sh
x osv sarif
```

扫描指定目录的 pip 项目的依赖生成统一的 SARIF 报告并以 JSON 格式输出

```sh
x osv sarif pip --json "<project dir>"
```

查询指定版本软件的漏洞

```sh
x osv q -p jq -v 1.7.1
```

查询指定软件的漏洞

```sh
x osv q -p OSS-Fuzz,jq
```

获取 OSV-2020-111 的漏洞信息并输出为 JSON 格式

```sh
x osv vuln --json OSV-2020-111
```

在 osv.dev 网站中搜索 git 相关的漏洞

```sh
x osv : git
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x osv ls](/mod/osv/ls.md) | 列出所有的 Cloud Storage |
| [x osv q](/mod/osv/q.md) | 查询给定软件包和版本的漏洞 |
| [x osv eco](/mod/osv/eco.md) | 列出 osv 支持的生态 |
| [x osv scanner](/mod/osv/scanner.md) | 使用 osv-scanner 扫描漏洞 |
| [x osv sarif](/mod/osv/sarif.md) | 采用 osv-scanner 扫描系统安装的软件包或本地项目的依赖并生成统一的 SARIF 报告 |
| [x osv vuln](/mod/osv/vuln.md) | 获取给定漏洞 ID 的漏洞信息 |
| [x osv ddgo](/mod/osv/ddgo.md) | 在 osv.dev 网站中搜索指定内容 |
| [x osv ddgoai](/mod/osv/ddgoai.md) | 在 osv.dev 网站中搜索指定内容并使用 AI 总结 |
