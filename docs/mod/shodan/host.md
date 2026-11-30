---
url: /mod/shodan/host.md
---
# x shodan host

查看和搜索域名信息

## 例子

使用Shodan下载一些与苹果公司（Apple）相关的数据(默认是 x_shodan_data.json 文件)

```sh
x shodan download --limit 10 apple
```

从下载的数据中获取主机的端口信息，并将结果以CSV格式输出

```sh
x shodan host csv -f x_shodan_data.json port
```

使用Shodan工具列出给定主机（8.8.8.8）的信息。

```sh
x shodan host ls 8.8.8.8
```

使用Shodan搜索baidu.com，并且通过"80"这个facet（维度）来过滤结果。

```sh
x shodan search --facet 80 baidu.com
```

回匹配查询的结果总数和请求

```sh
x shodan host count google.com
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | 交互式 UI 查看域名详细信息 |
| [x shodan host ll](#x-shodan-host-ll) | 终端表格查看域名详细信息 |
| [x shodan host csv](#x-shodan-host-csv) | 把 json 数据转换成 csv 格式的数据并提取相关信息 |
| [x shodan host count](#x-shodan-host-count) | 返回匹配查询的结果总数和请求 |
| [x shodan host search](#x-shodan-host-search) | 搜索域名 |
| [x shodan host download](#x-shodan-host-download) | 下载搜索结果并将其保存在一个 JSON 文件中 |


### x shodan host ls

交互式 UI 查看域名详细信息


- **使用**:

```sh
x shodan host ls
```

### x shodan host ll

终端表格查看域名详细信息


- **使用**:

```sh
x shodan host ll
```

### x shodan host csv

把 json 数据转换成 csv 格式的数据并提取相关信息


- **使用**:

```sh
x shodan host csv [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | path of JSON file or path of compressed file |


### x shodan host count

返回匹配查询的结果总数和请求


- **使用**:

```sh
x shodan host count
```

### x shodan host search

搜索域名


- **使用**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Shodan 搜索查询 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--facet` | 获取摘要信息,用逗号分隔 |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | 列出所有搜索维度 |
| [x shodan host search filter](#x-shodan-host-search-filter) | 列出所有搜索时可过滤的选项 |


### x shodan host search facet

列出所有搜索维度


- **使用**:

```sh
x shodan host search facet
```

### x shodan host search filter

列出所有搜索时可过滤的选项


- **使用**:

```sh
x shodan host search filter
```

### x shodan host download

下载搜索结果并将其保存在一个 JSON 文件中


- **使用**:

```sh
x shodan host download [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 筛选条件 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--limit` | 下载的最大条数 |
| `--all` | 下载的全部 |
| `--file` | 保存数据的文件名 |
