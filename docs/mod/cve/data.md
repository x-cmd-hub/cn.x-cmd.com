---
url: /mod/cve/data.md
---
# x cve data

管理本地 CVE 缓存；查询路径、状态、远程地址

## 例子

显示缓存路径、镜像地址、每个年份文件的年龄

```sh
x cve data status
```

并发刷新 manifest 和所有年份文件

```sh
x cve data update
```

打印缓存根目录

```sh
x cve data root
```

打印 fetcher 所访问的上游基地址

```sh
x cve data base
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | 显示缓存目录、镜像地址、每个年份文件的年龄（默认子命令） |
| [x cve data update](#x-cve-data-update) | 刷新 manifest 与所有年份文件（HTTP/2 并发） |
| [x cve data root](#x-cve-data-root) | 打印本地缓存根路径 |
| [x cve data index](#x-cve-data-index) | 打印 index.tsv 的本地路径 |
| [x cve data year](#x-cve-data-year) | 打印指定年份 cve-YYYY.tsv 的本地路径 |
| [x cve data base](#x-cve-data-base) | 打印上游基地址（取决于 --tag / --ghproxy） |
| [x cve data ensure-index](#x-cve-data-ensure-index) | 若 index.tsv 缺失或过期则下载（1 天 TTL） |
| [x cve data ensure-year](#x-cve-data-ensure-year) | 若 cve-YYYY.tsv 缺失或过期则下载（当年 1 天 TTL，往年 30 天 TTL） |
| [x cve data ensure-years](#x-cve-data-ensure-years) | 一次 curl 调用并发下载多个年份（HTTP/2 多路复用） |
| [x cve data fetch](#x-cve-data-fetch) | 将单个 URL 下载到本地文件（高级接口） |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | 并发下载多个 URL（高级接口） |


### x cve data status

显示缓存目录、镜像地址、每个年份文件的年龄（默认子命令）


- **使用**:

```sh
x cve data status
```

### x cve data update

刷新 manifest 与所有年份文件（HTTP/2 并发）


- **使用**:

```sh
x cve data update|refresh
```

### x cve data root

打印本地缓存根路径


- **使用**:

```sh
x cve data root
```

### x cve data index

打印 index.tsv 的本地路径


- **使用**:

```sh
x cve data index
```

### x cve data year

打印指定年份 cve-YYYY.tsv 的本地路径


- **使用**:

```sh
x cve data year <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 4 位年份，例如 2024 |


### x cve data base

打印上游基地址（取决于 --tag / --ghproxy）


- **使用**:

```sh
x cve data base
```

### x cve data ensure-index

若 index.tsv 缺失或过期则下载（1 天 TTL）


- **使用**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

若 cve-YYYY.tsv 缺失或过期则下载（当年 1 天 TTL，往年 30 天 TTL）


- **使用**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

一次 curl 调用并发下载多个年份（HTTP/2 多路复用）


- **使用**:

```sh
x cve data ensure-years
```

### x cve data fetch

将单个 URL 下载到本地文件（高级接口）


- **使用**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

并发下载多个 URL（高级接口）


- **使用**:

```sh
x cve data fetch-parallel
```