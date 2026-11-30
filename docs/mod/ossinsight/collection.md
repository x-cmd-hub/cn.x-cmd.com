---
url: /mod/ossinsight/collection.md
---
# x ossinsight collection

获取 collections 数据

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ossinsight collection ls](#x-ossinsight-collection-ls) | 列出所有 collections |
| [x ossinsight collection hot](#x-ossinsight-collection-hot) | 列出热门 collections |
| [x ossinsight collection ranking](#x-ossinsight-collection-ranking) | 获取 collection 仓库排名 |
| [x ossinsight collection repos](#x-ossinsight-collection-repos) | 获取 collection 中的仓库列表 |


### x ossinsight collection ls

列出所有 collections


- **例子**:

列出所有 collections（默认交互表格）

```sh
x ossinsight collection ls
```

以 CSV 格式列出 collections

```sh
x ossinsight collection ls --csv
```

以 TSV 格式列出 collections

```sh
x ossinsight collection ls --tsv
```

以 JSON 格式列出 collections

```sh
x ossinsight collection ls --json
```

以 YAML 格式列出 collections

```sh
x ossinsight collection ls --yml
```

- **使用**:

```sh
x ossinsight collection ls
```

### x ossinsight collection hot

列出热门 collections


- **例子**:

列出热门 collections（默认交互表格）

```sh
x ossinsight collection hot
```

以 CSV 格式列出热门 collections

```sh
x ossinsight collection hot --csv
```

以 JSON 格式列出热门 collections

```sh
x ossinsight collection hot --json
```

- **使用**:

```sh
x ossinsight collection hot
```

### x ossinsight collection ranking

获取 collection 仓库排名


- **例子**:

按 stars 获取 collection 排名

```sh
x ossinsight collection ranking <collection-id> --type stars
```

按 issues 获取 collection 排名

```sh
x ossinsight collection ranking <collection-id> --type issues
```

按 prs 获取 collection 排名

```sh
x ossinsight collection ranking <collection-id> --type prs
```

按 90 天周期获取排名

```sh
x ossinsight collection ranking <collection-id> --period 90d
```

- **使用**:

```sh
x ossinsight collection ranking
```

### x ossinsight collection repos

获取 collection 中的仓库列表


- **例子**:

获取 collection 中的仓库

```sh
x ossinsight collection repos <collection-id>
```

获取第二页仓库

```sh
x ossinsight collection repos <collection-id> --page 2
```

每页 50 条

```sh
x ossinsight collection repos <collection-id> --page-size 50
```

- **使用**:

```sh
x ossinsight collection repos
```