---
url: /mod/ossinsight/stargazer.md
---
# x ossinsight stargazer

获取仓库关注者数据

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ossinsight stargazer ls](#x-ossinsight-stargazer-ls) | 获取仓库关注者列表 |
| [x ossinsight stargazer countries](#x-ossinsight-stargazer-countries) | 获取仓库关注者国家分布 |
| [x ossinsight stargazer history](#x-ossinsight-stargazer-history) | 获取仓库关注者历史趋势 |
| [x ossinsight stargazer orgs](#x-ossinsight-stargazer-orgs) | 获取仓库关注者组织分布 |


### x ossinsight stargazer ls

获取仓库关注者列表


- **例子**:

获取仓库关注者列表

```sh
x ossinsight stargazer ls <owner/repo>
```

按 30 天周期获取

```sh
x ossinsight stargazer ls <owner/repo> --period 30d
```

以 CSV 格式获取

```sh
x ossinsight stargazer ls <owner/repo> --csv
```

以 JSON 格式获取

```sh
x ossinsight stargazer ls <owner/repo> --json
```

- **使用**:

```sh
x ossinsight stargazer ls
```

### x ossinsight stargazer countries

获取仓库关注者国家分布


- **例子**:

获取关注者国家分布

```sh
x ossinsight stargazer countries <owner/repo>
```

按 7 天周期获取

```sh
x ossinsight stargazer countries <owner/repo> --period 7d
```

以 JSON 格式获取

```sh
x ossinsight stargazer countries <owner/repo> --json
```

- **使用**:

```sh
x ossinsight stargazer countries
```

### x ossinsight stargazer history

获取仓库关注者历史趋势


- **例子**:

获取关注者历史趋势

```sh
x ossinsight stargazer history <owner/repo>
```

按 30 天周期获取

```sh
x ossinsight stargazer history <owner/repo> --period 30d
```

以 JSON 格式获取

```sh
x ossinsight stargazer history <owner/repo> --json
```

- **使用**:

```sh
x ossinsight stargazer history
```

### x ossinsight stargazer orgs

获取仓库关注者组织分布


- **例子**:

获取关注者组织分布

```sh
x ossinsight stargazer orgs <owner/repo>
```

获取第二页

```sh
x ossinsight stargazer orgs <owner/repo> --page 2
```

以 JSON 格式获取

```sh
x ossinsight stargazer orgs <owner/repo> --json
```

- **使用**:

```sh
x ossinsight stargazer orgs
```