---
url: /mod/mac.md
---
# x mac

mac 模块集成了 MacOS 用户需要的各种实用功能，目标是方便用户使用脚本自动化或者远程管理 MacOS。

## 例子

使用指纹( touchid ) 进行 sudo 验证, 失败时将重启密码验证

```sh
x mac tidsudo enable
```

打开 claudecode，但禁止访问 "$HOME/.bitcoin"、 "$HOME/.ssh"、 "$HOME/Library"

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

启用别名功能, 不提供参数, 则默认为 m, 以后可以使用 m 代替 x mac

```sh
x mac alias enable
```

显示系统信息

```sh
x mac info
```

获取电池信息

```sh
x mac b
```

将输出音量调整为 24%

```sh
x mac vol set 24
```

测试网络质量

```sh
x mac net test
```

桌面锁屏

```sh
x mac lock
```

进入睡眠模式

```sh
x mac sleep
```

忽略警告，强制关机

```sh
x mac shutdown -y
```

清空废纸篓

```sh
x mac trash empty
```

显示磁盘列表

```sh
x mac disk ls
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac info](/mod/mac/info.md) | 显示系统信息 |
| [x mac mem](/mod/mac/mem.md) | 显示系统内存使用情况 (基于 vm_stat) |
| [x mac battery](/mod/mac/battery.md) | 获取电池信息 |
| [x mac alias](/mod/mac/alias.md) | 设置 `x mac` 命令的别名 |
| [x mac note](/mod/mac/note.md) | Apple Notes 的 CLI |
| [x mac re](/mod/mac/re.md) | Apple Reminders 的 CLI |
| [x mac lock](/mod/mac/lock.md) | 桌面锁屏 |
| [x mac screensave](/mod/mac/screensave.md) | 启动屏幕保护 |
| [x mac sleep](/mod/mac/sleep.md) | 进入睡眠模式 |
| [x mac restart](/mod/mac/restart.md) | 重启系统 |
| [x mac logout](/mod/mac/logout.md) | 注销当前用户 |
| [x mac shutdown](/mod/mac/shutdown.md) | 关机 |
| [x mac sysctl](/mod/mac/sysctl.md) | 快速交互访问 sysctl 数据 |
| [x mac vol](/mod/mac/vol.md) | 管理输出音量 |
| [x mac disk](/mod/mac/disk.md) | 管理磁盘 |
| [x mac bluetooth](/mod/mac/bluetooth.md) | 管理蓝牙 |
| [x mac proxy](/mod/mac/proxy.md) | 管理 Wi-Fi 的网络代理（'x mac wifi proxy' 的快捷命令） |
| [x mac wifi](/mod/mac/wifi.md) | 管理 Wi-Fi |
| [x mac net](/mod/mac/net.md) | 管理网络 |
| [x mac sshd](/mod/mac/sshd.md) | 管理 OpenSSH 服务器 |
| [x mac fw](/mod/mac/fw.md) | 管理防火墙 |
| [x mac ntp](/mod/mac/ntp.md) | 管理网络时间同步（NTP）功能 |
| [x mac airdrop](/mod/mac/airdrop.md) | 管理隔空投送（AirDrop） |
| [x mac vpn](/mod/mac/vpn.md) | 管理 VPN 连接 |
| [x mac dock](/mod/mac/dock.md) | 管理程序坞 |
| [x mac wallpaper](/mod/mac/wallpaper.md) | 桌面壁纸管理 |
| [x mac launchpad](/mod/mac/launchpad.md) | 启动台管理 |
| [x mac appid](/mod/mac/appid.md) | 列出安装在 /Applications 目录的应用程序及其 App ID |
| [x mac trash](/mod/mac/trash.md) | 管理废纸篓 |
| [x mac as](/mod/mac/as.md) | 管理 Mac App Store |
| [x mac tidsudo](/mod/mac/tidsudo.md) | 管理指纹 (TouchID) 对 sudo 认证的支持 |
| [x mac systemsetup](/mod/mac/systemsetup.md) | 系统设置 (System Settings) |
| [x mac name](/mod/mac/name.md) | 管理设备的名称 |
| [x mac lang](/mod/mac/lang.md) | 管理系统语言设置 |
| [x mac sandbox](/mod/mac/sandbox.md) | 沙盒, 对 macOS 的 sandbox-exec 进行封装; 用户现在可以采用 `-0|-1|-3|-5|-9` 进行基本权限的设置, 并增删权限. |
