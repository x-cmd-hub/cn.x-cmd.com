---
url: /mod/shodan/geo.md
---
# x shodan geo

从位于不同地理区域的云服务器发出ping命令或发送DNS请求。

## 例子

从云上对 8.8.8.8 目标主机的 ping 查询

```sh
x shodan geo ping 8.8.8.8
```

从多个地理位置对 8.8.8.8 目标主机的 ping 查询

```sh
x shodan geo geoping 8.8.8.8
```

从云上对 google.com 目标主机的 dns 查询

```sh
x shodan geo dns google.com
```

从多个地理位置对 google.com 目标主机的 dns 查询

```sh
x shodan geo dns1 google.com
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan geo ping](#x-shodan-geo-ping) | 从位于不同地理位置的云主机对目标主机进行 ping 查询 (This API probably don't work) |
| [x shodan geo geoping](#x-shodan-geo-geoping) | 从多个地理位置运行目标主机的 ping 查询 |
| [x shodan geo dns](#x-shodan-geo-dns) | 在云上运行目标主机的 dns 查询 |
| [x shodan geo dns1](#x-shodan-geo-dns1) | 从多个地理位置运行目标主机的 dns 查询 |


### x shodan geo ping

从位于不同地理位置的云主机对目标主机进行 ping 查询 (This API probably don't work)


- **使用**:

```sh
x shodan geo ping <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | IP |


### x shodan geo geoping

从多个地理位置运行目标主机的 ping 查询


- **使用**:

```sh
x shodan geo geoping <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | IP |


### x shodan geo dns

在云上运行目标主机的 dns 查询


- **使用**:

```sh
x shodan geo dns <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | domain |


### x shodan geo dns1

从多个地理位置运行目标主机的 dns 查询


- **使用**:

```sh
x shodan geo dns1 <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | domain |
