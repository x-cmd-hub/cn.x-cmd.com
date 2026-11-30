---
url: /mod/wifi/cookbook-1.md
---

# 不只是看 WiFi 信息，还能扫描、连网、管密码

macOS 上操作 WiFi 的命令又长又难记——`networksetup` 扫个网要一长串参数，`airport` 连网还得先找到它的路径。做现场运维或者帮别人排查网络问题，根本记不住这些命令。

`x wifi` 不只是看信息，还能扫描、连网、管理已保存的网络。信号强度还带颜色标记，不用猜哪个信号好。

## 快速上手

```bash
x wifi                        # 网卡信息 + 可用网络
```

![x wifi](/image/mod/wifi.1_1.webp)

按用途分了几个子命令：

- **`x wifi`**：网卡信息 + 可用网络列表，快速了解当前 WiFi 环境
- **`x wifi scan`**：扫描附近的 AP，信号强度带颜色标记
- **`x wifi connect SSID password`**：直接连接 WiFi
- **`x wifi prefer ls`**：查看系统已保存的网络列表

## 常见问题

### Q: scan 出来很多 SSID 显示 `<redacted>` 怎么办？

这是 macOS 的隐私限制。从 macOS 10.15 开始，未启用定位服务的应用无法获取 WiFi SSID。解决方法：在「系统设置 → 隐私与安全 → 定位服务」中，为你使用的终端应用（Terminal、iTerm2 等）启用定位服务。

### Q: stat 和 scan 有什么区别？

- **`x wifi stat`**：显示所有可用网络（当前连接 + 扫描到的），当前连接在 CUR 列用 `*` 标记，附带网卡类型和状态信息
- **`x wifi scan`**：只扫附近网络，额外显示 SAVED 列标记已知/首选网络
- 简单说：stat 侧重"当前连了什么"，scan 侧重"周围有什么"

### Q: 如何连接企业网络（EAP / 802.1X）？

`x wifi connect` 目前只支持 WPA/WPA2 Personal（即普通密码认证），不支持企业级的 EAP/802.1X 认证（如 PEAP、EAP-TLS、EAP-TTLS 等）。
