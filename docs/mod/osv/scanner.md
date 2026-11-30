---
url: /mod/osv/scanner.md
---
# x osv scanner

使用 osv-scanner 扫描漏洞

## 例子

使用 osv-scanner 扫描 Python,Node.js 等项目

```sh
x osv scanner project/dir/
```

使用 osv-scanner 扫描特定文件以检查其中的软件包，如 requirements.txt、package-lock.json

```sh
x osv scanner --lockfile requirements.txt
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | 扫描各种介质的依赖关系并将其与 OSV 数据库进行匹配 |
| [x osv scanner fix](#x-osv-scanner-fix) | [实验] 扫描清单和/或锁文件以查找漏洞并提出修复建议 |


### x osv scanner scan

扫描各种介质的依赖关系并将其与 OSV 数据库进行匹配


- **使用**:

```sh
x osv scanner scan
```

### x osv scanner fix

[实验] 扫描清单和/或锁文件以查找漏洞并提出修复建议


- **使用**:

```sh
x osv scanner fix
```