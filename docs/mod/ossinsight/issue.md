---
url: /mod/ossinsight/issue.md
---
# x ossinsight issue

获取仓库 Issue 创建者数据

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ossinsight issue ls](#x-ossinsight-issue-ls) | 获取 Issue 创建者列表 |
| [x ossinsight issue countries](#x-ossinsight-issue-countries) | 获取 Issue 创建者国家分布 |
| [x ossinsight issue history](#x-ossinsight-issue-history) | 获取 Issue 创建历史趋势 |
| [x ossinsight issue orgs](#x-ossinsight-issue-orgs) | 获取 Issue 创建者组织分布 |


### x ossinsight issue ls

获取 Issue 创建者列表


- **例子**:

获取 Issue 创建者列表

```sh
x ossinsight issue ls <owner/repo>
```

按 30 天周期获取

```sh
x ossinsight issue ls <owner/repo> --period 30d
```

以 CSV 格式获取

```sh
x ossinsight issue ls <owner/repo> --csv
```

以 JSON 格式获取

```sh
x ossinsight issue ls <owner/repo> --json
```

- **使用**:

```sh
x ossinsight issue ls
```

### x ossinsight issue countries

获取 Issue 创建者国家分布


- **例子**:

获取 Issue 创建者国家分布

```sh
x ossinsight issue countries <owner/repo>
```

以 JSON 格式获取

```sh
x ossinsight issue countries <owner/repo> --json
```

- **使用**:

```sh
x ossinsight issue countries
```

### x ossinsight issue history

获取 Issue 创建历史趋势


- **例子**:

获取 Issue 创建历史趋势

```sh
x ossinsight issue history <owner/repo>
```

以 JSON 格式获取

```sh
x ossinsight issue history <owner/repo> --json
```

- **使用**:

```sh
x ossinsight issue history
```

### x ossinsight issue orgs

获取 Issue 创建者组织分布


- **例子**:

获取 Issue 创建者组织分布

```sh
x ossinsight issue orgs <owner/repo>
```

以 JSON 格式获取

```sh
x ossinsight issue orgs <owner/repo> --json
```

- **使用**:

```sh
x ossinsight issue orgs
```