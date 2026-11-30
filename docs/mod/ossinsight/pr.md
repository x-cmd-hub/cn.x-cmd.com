---
url: /mod/ossinsight/pr.md
---
# x ossinsight pr

获取仓库 PR 创建者数据

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ossinsight pr ls](#x-ossinsight-pr-ls) | 获取 PR 创建者列表 |
| [x ossinsight pr countries](#x-ossinsight-pr-countries) | 获取 PR 创建者国家分布 |
| [x ossinsight pr history](#x-ossinsight-pr-history) | 获取 PR 创建历史趋势 |
| [x ossinsight pr orgs](#x-ossinsight-pr-orgs) | 获取 PR 创建者组织分布 |


### x ossinsight pr ls

获取 PR 创建者列表


- **例子**:

获取 PR 创建者列表

```sh
x ossinsight pr ls <owner/repo>
```

按 30 天周期获取

```sh
x ossinsight pr ls <owner/repo> --period 30d
```

以 CSV 格式获取

```sh
x ossinsight pr ls <owner/repo> --csv
```

以 JSON 格式获取

```sh
x ossinsight pr ls <owner/repo> --json
```

- **使用**:

```sh
x ossinsight pr ls
```

### x ossinsight pr countries

获取 PR 创建者国家分布


- **例子**:

获取 PR 创建者国家分布

```sh
x ossinsight pr countries <owner/repo>
```

以 JSON 格式获取

```sh
x ossinsight pr countries <owner/repo> --json
```

- **使用**:

```sh
x ossinsight pr countries
```

### x ossinsight pr history

获取 PR 创建历史趋势


- **例子**:

获取 PR 创建历史趋势

```sh
x ossinsight pr history <owner/repo>
```

以 JSON 格式获取

```sh
x ossinsight pr history <owner/repo> --json
```

- **使用**:

```sh
x ossinsight pr history
```

### x ossinsight pr orgs

获取 PR 创建者组织分布


- **例子**:

获取 PR 创建者组织分布

```sh
x ossinsight pr orgs <owner/repo>
```

以 JSON 格式获取

```sh
x ossinsight pr orgs <owner/repo> --json
```

- **使用**:

```sh
x ossinsight pr orgs
```