---
url: /mod/shodan/query.md
---
# x shodan query

查询搜索

## 例子

列出可使用的的搜索查询条件

```sh
x shodan query ls
```

搜列出最受欢迎的标签

```sh
x shodan query tag
```

搜索 80 相关的维度的条件

```sh
x shodan query search 80
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | 列出可使用的的搜索查询条件 |
| [x shodan query search](#x-shodan-query-search) | 搜索已保存的搜索查询目录 |
| [x shodan query tag](#x-shodan-query-tag) | 搜列出最受欢迎的标签 |


### x shodan query ls

列出可使用的的搜索查询条件


- **使用**:

```sh
x shodan query ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 CSV 格式输出获取数据 |
| `--app` | 交互式 UI 展示数据 |


### x shodan query search

搜索已保存的搜索查询目录


- **使用**:

```sh
x shodan query search [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 CSV 格式输出获取数据 |
| `--app` | 交互式 UI 展示数据 |


### x shodan query tag

搜列出最受欢迎的标签


- **使用**:

```sh
x shodan query tag [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 CSV 格式输出获取数据 |
| `--app` | 交互式 UI 展示数据 |
