---
url: /mod/mac/wifi.md
---
# x mac wifi

管理 Wi-Fi

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | 扫描所有的 wifi 接口和附近可用的 wifi |
| [x mac wifi status](#x-mac-wifi-status) | 获取 wifi 状态 |
| [x mac wifi enable](#x-mac-wifi-enable) | 启用 wifi |
| [x mac wifi disable](#x-mac-wifi-disable) | 禁用 wifi |
| [x mac wifi connect](#x-mac-wifi-connect) | 连接指定 wifi |
| [x mac wifi prefer](#x-mac-wifi-prefer) | 管理首选/已被记住的 wifi |
| [x mac wifi proxy](#x-mac-wifi-proxy) | 管理 Wi-Fi 的网络代理 |


### x mac wifi scan

扫描所有的 wifi 接口和附近可用的 wifi


- **使用**:

```sh
x mac wifi scan
```

### x mac wifi status

获取 wifi 状态


- **使用**:

```sh
x mac wifi status
```

### x mac wifi enable

启用 wifi


- **使用**:

```sh
x mac wifi enable
```

### x mac wifi disable

禁用 wifi


- **使用**:

```sh
x mac wifi disable
```

### x mac wifi connect

连接指定 wifi


- **使用**:

```sh
x mac wifi connect <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | wifi 名 |
| `#2` | wifi 密码 |


### x mac wifi prefer

管理首选/已被记住的 wifi


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | 列出首选/已被记住的 wifi |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | 遗忘首选/已被记住的 wifi |


### x mac wifi prefer ls

列出首选/已被记住的 wifi


- **使用**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

遗忘首选/已被记住的 wifi


- **使用**:

```sh
x mac wifi prefer forget <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | wifi 名 |


### x mac wifi proxy

管理 Wi-Fi 的网络代理


- **例子**:

查看当前 Wi-Fi 网络代理状态

```sh
x mac wifi proxy
```

启用 Wi-Fi 网络代理并设置代理为 127.0.0.1:8080

```sh
x mac wifi proxy enable 127.0.0.1:8080
```

启用 Wi-Fi 网络代理并设置代理为 127.0.0.1:8080

```sh
x mac wifi proxy enable 8080
```

禁用 Wi-Fi 网络代理

```sh
x mac wifi proxy disable
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | 查看当前 Wi-Fi 网络代理状态 |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | 启用 Wi-Fi 网络代理并设置代理服务器和端口 |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | 禁用 Wi-Fi 网络代理 |


### x mac wifi proxy status

查看当前 Wi-Fi 网络代理状态


- **使用**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

启用 Wi-Fi 网络代理并设置代理服务器和端口


- **使用**:

```sh
x mac wifi proxy enable <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 代理服务器和端口 (格式为 &lt;port&gt;, 或者 &lt;server ip&gt;:&lt;port&gt;) |


### x mac wifi proxy disable

禁用 Wi-Fi 网络代理


- **使用**:

```sh
x mac wifi proxy disable
```