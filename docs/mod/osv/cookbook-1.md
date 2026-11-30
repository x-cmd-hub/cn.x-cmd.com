---
url: /mod/osv/cookbook-1.md
---

# x osv - 开源漏洞扫描与查询工具

`x osv` 模块是用于与 OSV (Open Source Vulnerabilities) 项目交互的命令行工具。OSV 项目旨在提供一个统一且易于访问的开源软件漏洞数据库，其官网为 [https://osv.dev](https://osv.dev)。`x osv` 帮助开发者和用户轻松获取开源漏洞信息，并集成漏洞扫描工具，从而更好地应对软件安全问题。

::: tip
OSV 是一个开源漏洞数据库，支持多种生态系统，包括 PyPI、npm、Go 等
:::

## 查询漏洞信息

`x osv q` 命令用于查询给定软件包和版本的漏洞。你可以指定软件包名 (`-p` 或 `--pkg`)、版本号 (`-v` 或 `--version`) 或提交哈希值 (`-c` 或 `--commit`) 来进行查询。

```bash
# 查询 jq 1.7.1 版本的漏洞
x osv q -p jq -v 1.7.1

# 查询 OSS-Fuzz 和 jq 的漏洞
x osv q -p OSS-Fuzz,jq

# 查询特定 commit 的相关漏洞
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## 获取漏洞详情

`x osv vuln` 命令用于获取特定漏洞 ID 的详细信息。你可以直接输入漏洞 ID (例如 `OSV-2020-111`，大小写不敏感)，并可选地使用 `--json` 或 `--yml` 参数指定输出格式。

```bash
# 获取 OSV-2020-111 的漏洞信息
x osv vuln OSV-2020-111

# 获取 OSV-2020-111 的漏洞信息，并以 JSON 格式输出
x osv vuln --json OSV-2020-111
```

## 列出支持的生态系统

`x osv eco` 命令列出 OSV 支持的所有生态系统。

```bash
x osv eco
```

## 使用 osv-scanner 扫描漏洞

`x osv scanner` 命令使用 `osv-scanner` 工具扫描各种媒介（例如项目目录、文件等）中的依赖项，并将结果与 OSV 数据库进行匹配。

```bash
# 扫描项目目录中的依赖项
x osv scanner project/dir/

# 扫描特定的文件 (例如 requirements.txt, package-lock.json)
x osv scanner --lockfile requirements.txt
```

::: info
`osv scanner fix` 命令 (实验性功能) 扫描清单和/或锁文件中的漏洞，并建议修复方案
:::

## 生成 SARIF 报告

`x osv sarif` 命令使用 `osv-scanner` 扫描系统安装的软件包或本地项目依赖项，并生成统一的 SARIF (Static Analysis Results Interchange Format) 报告。你可以选择扫描不同的包管理器 (例如 `dpkg`, `apk`, `pip`, `npm`, `docker`)，并指定输出格式 (例如 `--json`, `--yml`, `--csv`)。

```bash
# 扫描 dpkg 包并生成 SARIF 报告
x osv sarif dpkg

# 扫描指定目录下的 npm 项目依赖项并生成 JSON 格式的 SARIF 报告
x osv sarif npm project/dir/ --json

# 扫描指定目录下的 pip 项目依赖项并生成 SARIF 报告
x osv sarif pip project/dir/
```

::: tip
`x osv sarif auto` 命令 (实验性功能) 自动扫描系统和项目漏洞 (目前仅支持自动扫描 pip 和 npm 项目)
:::

## 在 osv.dev 网站搜索

`x osv :` 命令 (使用 `:` 作为前缀)  在 osv.dev 网站上搜索指定内容。`x osv ::` 命令 (使用 `::` 作为前缀)  在 osv.dev 网站上搜索指定内容并使用 AI 进行总结。

```bash
# 在 osv.dev 网站搜索 "git" 相关的漏洞
x osv : git

# 在 osv.dev 网站搜索 "git" 并使用 AI 总结
x osv :: git
```

## 总结

`x osv` 提供了一套完整的工具集，用于查询、扫描和分析开源软件漏洞。通过结合不同的命令和参数，你可以高效地管理和解决项目中的安全问题。  请访问 [https://x-cmd.com](https://x-cmd.com) 获取更多信息。
