---
url: /mod/termux/cookbook-3.md
---

# Termux API 高效用法

[Termux:API](https://github.com/termux/termux-api) 为 Termux 提供了访问 Android 系统功能的接口，使用户可以通过命令行控制设备的一些硬件能力，如电池信息、震动、短信、TTS 朗读等。然而原生命令较为分散，使用上存在一定门槛。

`x-cmd` 对这些功能进行了封装，统一整合为 `m` 命令集，使相关操作更易于调用和记忆，对新手用户更加友好。


## 使用案例

### 📊 `m info`: 获取 Termux 系统环境信息

显示包括 Android 版本、CPU 架构、应用权限、包版本等内容，一目了然，适合诊断、调试与反馈。
```bash
m info
```
![info](/image/mod/termux_info.webp)
### 2. 🎙️ `m say`：让终端开口说话

调用系统语音引擎朗读指定内容（需设备支持 TTS）。
```bash
m say "你好，Termux 用户"
```
> 适用于语音提醒、提示助手，甚至是“会说话”的自动化脚本。只要系统支持语音（大多数 Android 设备已预装），即可开口发声！

### 💬 `m sms`: 终端操控短信

无需第三方 App，通过命令行直接读写手机短信：

```bash
m sms ls                    # 读取最近短信
m sms send -n <phone> "你好"   # 发送短信
```

默认读取最近 100 条短信，结构清晰、输出整洁。适合自动备份、内容监控、测试自动化等场景。
![sms](/image/mod/termux_sms.webp)

---

### 🔋 `m battery`: 掌控电池状态

实时查看电池状态：x-cmd 会以结构化方式显示当前电池百分比、是否在充电、健康状况、电压等信息。

```bash
m battery
```

适用于远程监控、低电判断、脚本触发等场景。例如，你可以写一个脚本，在电量低于 15% 时发出通知或自动执行某个命令。
![battery](/image/mod/termux_battery.webp)

---

### 🌐 `m open` / `m br`: 终端打开网页与文件

打开本地文件或在线链接：
```bash
m open https://x-cmd.com
m open ./mydoc.pdf
```

专注网页跳转：

```bash
m br baidu.com
```

###  📳 m vibrate: 控制手机震动

让手机震动指定时长（单位：毫秒），默认 200ms。
```bash
m vibrate              # 默认震动 200ms
m vibrate 1000         # 震动 1 秒m vibrate -f 3000      # 强制震动 3 秒（即使静音）
```

## 如何安装 Termux:API

最佳流程:

1. **先安装 Termux:API** 这个应用（ Termux官方推荐采用 f-droid 应用商店下载, 或者 [Termux:API 插件](https://github.com/termux/termux-api/releases) ）
2. **再安装 Termux 主应用** ( Termux官方 推荐采用 f-droid 应用商店下载, 或者 [Termux 主应用](https://github.com/termux/termux-app/releases) )
3. 按照顺序启动 **Termux:API** 和 **Termux App**。
4. 在 Termux 终端中安装 termux-api (使用 termux pkg 安装)
```bash
pkg update
pkg install termux-api
```

**注意事项：**
1. **权限管理**
   Termux 应用会根据功能需要申请相关权限，请按需授予。
2. **后台运行要求**
   - 必须同时保持 **Termux:API** 和 **Termux** 主应用在后台运行
   - **运行机制说明**：
     - Termux 主应用（Client）通过 `termux-api` 工具包与 Termux:API（Server）交互
     - Termux:API 作为服务端提供系统级功能支持
   - **关键要求**：使用 `termux-api` 功能时，必须确保 Termux:API 应用处于活跃状态
> 📌 **提示**：部分安卓系统可能会限制后台服务。

## 总结：更高效地调用 Termux 与 Android 功能
Termux 本身已具备访问 Android 系统能力的接口，但使用相对分散。通过 x-cmd 提供的 m 命令封装，用户可以在不记忆复杂命令的前提下，快速调用语音、短信、电池、震动等功能。

这一工具适合希望将 Termux 用于自动化脚本、系统监控、数据提醒等场景的开发者或终端用户，提升了实际可用性和操作效率。

