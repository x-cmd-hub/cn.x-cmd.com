---
url: /mod/mac/ntp.md
---
# x mac ntp

管理网络时间同步（NTP）功能

## 例子

显示当前 NTP 状态

```sh
x mac ntp status
```

启用网络时间同步，使系统自动同步时间

```sh
x mac ntp enable
```

设置 NTP 服务器为 time.asia.apple.com

```sh
x mac ntp set time.asia.apple.com
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | 显示当前 NTP 状态，包括是否启用和使用的时间服务器 |
| [x mac ntp enable](#x-mac-ntp-enable) | 启用网络时间同步，使系统自动同步时间 |
| [x mac ntp disable](#x-mac-ntp-disable) | 禁用网络时间同步，停止自动同步时间 |
| [x mac ntp set](#x-mac-ntp-set) | 设置 NTP 服务器地址 |


### x mac ntp status

显示当前 NTP 状态，包括是否启用和使用的时间服务器


- **使用**:

```sh
x mac ntp status
```

### x mac ntp enable

启用网络时间同步，使系统自动同步时间


- **使用**:

```sh
x mac ntp enable
```

### x mac ntp disable

禁用网络时间同步，停止自动同步时间


- **使用**:

```sh
x mac ntp disable
```

### x mac ntp set

设置 NTP 服务器地址


- **使用**:

```sh
x mac ntp set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | NTP 服务器地址 |
