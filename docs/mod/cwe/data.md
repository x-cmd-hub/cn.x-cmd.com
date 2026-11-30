---
url: /mod/cwe/data.md
---
# x cwe data

管理本地 CWE 缓存；查询路径、状态、远程地址

## 例子

显示缓存路径、镜像地址、目录年龄

```sh
x cwe data status
```

从 MITRE 重新下载目录

```sh
x cwe data update
```

打印缓存根目录

```sh
x cwe data root
```

打印 fetcher 所访问的上游基地址

```sh
x cwe data base
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cwe data status](#x-cwe-data-status) | 显示缓存目录、镜像地址、目录年龄（默认子命令） |
| [x cwe data update](#x-cwe-data-update) | 从 MITRE 刷新目录（强制重新下载） |
| [x cwe data root](#x-cwe-data-root) | 打印本地缓存根路径 |
| [x cwe data csv](#x-cwe-data-csv) | 打印已缓存 2000.csv 的本地路径 |
| [x cwe data zip](#x-cwe-data-zip) | 打印已缓存 2000.csv.zip 的本地路径 |
| [x cwe data base](#x-cwe-data-base) | 打印上游基地址（取决于 --tag） |
| [x cwe data ensure](#x-cwe-data-ensure) | 若目录缺失或过期则下载（30 天 TTL） |
| [x cwe data fetch](#x-cwe-data-fetch) | 将单个 URL 下载到本地文件（高级接口） |


### x cwe data status

显示缓存目录、镜像地址、目录年龄（默认子命令）


- **使用**:

```sh
x cwe data status
```

### x cwe data update

从 MITRE 刷新目录（强制重新下载）


- **使用**:

```sh
x cwe data update|refresh
```

### x cwe data root

打印本地缓存根路径


- **使用**:

```sh
x cwe data root
```

### x cwe data csv

打印已缓存 2000.csv 的本地路径


- **使用**:

```sh
x cwe data csv
```

### x cwe data zip

打印已缓存 2000.csv.zip 的本地路径


- **使用**:

```sh
x cwe data zip
```

### x cwe data base

打印上游基地址（取决于 --tag）


- **使用**:

```sh
x cwe data base
```

### x cwe data ensure

若目录缺失或过期则下载（30 天 TTL）


- **使用**:

```sh
x cwe data ensure
```

### x cwe data fetch

将单个 URL 下载到本地文件（高级接口）


- **使用**:

```sh
x cwe data fetch
```