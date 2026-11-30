---
url: /mod/shodan/scan.md
---
# x shodan scan

扫描管理

## 例子

获取所有已创建的扫描列表，并使用交互式用户界面进行显示

```sh
x shodan scan ls
```

获取所有已创建的扫描列表，并以终端表格的形式显示

```sh
x shodan scan ll
```

根据给定的 ID 来获取扫描信息

```sh
x shodan scan info <scan ID>
```

列出 Shodan 正在互联网上爬取的所有端口

```sh
x shodan scan port
```

列出通过Shodan执行按需互联网扫描时可以使用的所有协议

```sh
x shodan scan protocol
```

请求 Shodan 爬取IP地址为 8.8.8.8 和 1.1.1.1 的 53/dns-udp 和 443/https 端口信息

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

使用 Shodan 爬取 443 端口和 https 协议的互联网

```sh
x shodan scan add --protocol https --port 443
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | 获取所有已创建的扫描列表，并使用交互式用户界面进行显示 |
| [x shodan scan ll](#x-shodan-scan-ll) | 获取所有已创建的扫描列表，并以终端表格的形式显示 |
| [x shodan scan port](#x-shodan-scan-port) | 列出 Shodan 正在互联网上爬取的所有端口 |
| [x shodan scan protocol](#x-shodan-scan-protocol) | 列出通过Shodan执行按需互联网扫描时可以使用的所有协议 |
| [x shodan scan info](#x-shodan-scan-info) | 根据给定的 ID 来获取扫描信息 |
| [x shodan scan create](#x-shodan-scan-create) | 请求 Shodan 爬取一个 IP/网络块 |
| [x shodan scan add](#x-shodan-scan-add) | 使用 Shodan 爬取特定端口和协议的互联网 |


### x shodan scan ls

获取所有已创建的扫描列表，并使用交互式用户界面进行显示


- **使用**:

```sh
x shodan scan ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 CSV 格式输出获取数据 |
| `--app` | 交互式 UI 展示数据 |


### x shodan scan ll

获取所有已创建的扫描列表，并以终端表格的形式显示


- **使用**:

```sh
x shodan scan ll
```

### x shodan scan port

列出 Shodan 正在互联网上爬取的所有端口


- **使用**:

```sh
x shodan scan port
```

### x shodan scan protocol

列出通过Shodan执行按需互联网扫描时可以使用的所有协议


- **使用**:

```sh
x shodan scan protocol
```

### x shodan scan info

根据给定的 ID 来获取扫描信息


- **使用**:

```sh
x shodan scan info
```

### x shodan scan create

请求 Shodan 爬取一个 IP/网络块


- **使用**:

```sh
x shodan scan create <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 提供一个 IP |


### x shodan scan add

使用 Shodan 爬取特定端口和协议的互联网


- **使用**:

```sh
x shodan scan add [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--protocol` |  | 查询端口的协议名称 |
| `--port` |  | 需要爬取互联网的端口 |
