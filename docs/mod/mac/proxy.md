---
url: /mod/mac/proxy.md
---
# x mac proxy

管理 Wi-Fi 的网络代理（'x mac wifi proxy' 的快捷命令）

## 例子

查看当前 Wi-Fi 网络代理状态

```sh
m proxy
```

启用 Wi-Fi 网络代理并设置代理为 127.0.0.1:8080

```sh
m proxy enable 127.0.0.1:8080
```

启用 Wi-Fi 网络代理并设置代理为 127.0.0.1:8080

```sh
m proxy enable 8080
```

禁用 Wi-Fi 网络代理

```sh
m proxy disable
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac proxy status](#x-mac-proxy-status) | 查看当前 Wi-Fi 网络代理状态 |
| [x mac proxy enable](#x-mac-proxy-enable) | 启用 Wi-Fi 网络代理并设置代理服务器和端口 |
| [x mac proxy disable](#x-mac-proxy-disable) | 禁用 Wi-Fi 网络代理 |


### x mac proxy status

查看当前 Wi-Fi 网络代理状态


- **使用**:

```sh
x mac proxy status
```

### x mac proxy enable

启用 Wi-Fi 网络代理并设置代理服务器和端口


- **使用**:

```sh
x mac proxy enable <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 代理服务器和端口 (格式为 &lt;port&gt;, 或者 &lt;server ip&gt;:&lt;port&gt;) |


### x mac proxy disable

禁用 Wi-Fi 网络代理


- **使用**:

```sh
x mac proxy disable
```