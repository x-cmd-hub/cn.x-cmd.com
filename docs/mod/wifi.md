---
url: /mod/wifi.md
---
# x wifi

WiFi 工具：多种模式（x wifi、x wifi info、x wifi stat、x wifi scan、x wifi connect 等），跨平台，支持 TTY 彩色输出


::: tip WiFi 工具多种模式：
- "x wifi"（默认 = sum）：接口硬件信息 + 所有可用网络表格
- "x wifi info"：WiFi 适配器硬件信息（网卡类型、MAC、固件、PHY 模式）
- "x wifi stat"：紧凑表格显示所有可用网络（当前 + 扫描到的），

  当前连接用 * 标记，类似 "x disk stat"
- "x wifi scan"：扫描附近网络，SAVED 列显示已知网络
- "x wifi connect"：连接 WiFi 网络
- "x wifi enable/disable"：开启/关闭 WiFi
- "x wifi prefer"：管理已保存/首选网络

跨平台（macOS/Linux/Windows），支持 TTY 彩色输出。
:::


## 例子

示例: 显示完整 WiFi 概览（info + 网络表格）

```sh
x wifi
```

示例: 强制刷新缓存，重新获取 WiFi 信息

```sh
x wifi info --fresh
```

示例: 显示所有可用网络表格

```sh
x wifi stat
```

示例: 扫描附近 WiFi 网络

```sh
x wifi scan
```

示例: 连接到加密网络

```sh
x wifi connect MyNetwork mypassword
```

示例: 列出已保存的网络

```sh
x wifi prefer ls
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x wifi sum](/mod/wifi/sum.md) | 显示完整 WiFi 概览（等同于直接运行 "x wifi"）。 |
| [x wifi info](/mod/wifi/info.md) | WiFi 适配器硬件信息。加 --simple 仅显示接口/网卡/MAC/状态。 |
| [x wifi stat](/mod/wifi/stat.md) | 所有可用网络紧凑表格。信号着色：绿/青/黄/红。 |
| [x wifi scan](/mod/wifi/scan.md) | 扫描附近网络：SSID、PHY、频道、安全、SAVED（* = 已知）、信号。 |
| [x wifi connect](/mod/wifi/connect.md) | 通过 SSID 连接 WiFi。加密网络需提供密码。 |
| [x wifi enable](/mod/wifi/enable.md) | 开启 WiFi。 |
| [x wifi disable](/mod/wifi/disable.md) | 关闭 WiFi。 |
| [x wifi prefer](/mod/wifi/prefer.md) | 管理已保存网络。ls: 列出, forget &lt;SSID&gt;: 移除。 |
