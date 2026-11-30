---
url: /mod/mac/fw.md
---
# x mac fw

管理防火墙

## 例子

显示防火墙的信息

```sh
x mac fw info
```

启用防火墙

```sh
x mac fw enable
```

将 Raycast 应用添加到防火墙规则中

```sh
x mac fw app add /Applications/Raycast.app
```

启用 Stealth Mode，防止主机响应 ping 和某些扫描

```sh
x mac fw stealth enable
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | 显示防火墙的信息 |
| [x mac fw enable](#x-mac-fw-enable) | 启用防火墙 |
| [x mac fw disable](#x-mac-fw-disable) | 禁用防火墙 |
| [x mac fw blockall](#x-mac-fw-blockall) | 控制防火墙的“阻止所有连接”模式 |
| [x mac fw app](#x-mac-fw-app) | 管理防火墙中的应用程序规则 |
| [x mac fw logging](#x-mac-fw-logging) | 管理防火墙日志记录 |
| [x mac fw stealth](#x-mac-fw-stealth) | 管理防火墙的 Stealth Mode（隐身模式） |


### x mac fw info

显示防火墙的信息


- **使用**:

```sh
x mac fw info
```

### x mac fw enable

启用防火墙


- **使用**:

```sh
x mac fw enable
```

### x mac fw disable

禁用防火墙


- **使用**:

```sh
x mac fw disable
```

### x mac fw blockall

控制防火墙的“阻止所有连接”模式


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | 启用“阻止所有连接”模式，拒绝所有传入连接 |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | 关闭“阻止所有连接”模式，允许符合规则的连接 |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | 查看当前“阻止所有连接”模式的状态 |


### x mac fw blockall enable

启用“阻止所有连接”模式，拒绝所有传入连接


- **使用**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

关闭“阻止所有连接”模式，允许符合规则的连接


- **使用**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

查看当前“阻止所有连接”模式的状态


- **使用**:

```sh
x mac fw blockall status
```

### x mac fw app

管理防火墙中的应用程序规则


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | 列出受防火墙管理的应用程序 |
| [x mac fw app add](#x-mac-fw-app-add) | 添加应用到防火墙规则 |
| [x mac fw app rm](#x-mac-fw-app-rm) | 从防火墙规则中移除指定应用 |


### x mac fw app ls

列出受防火墙管理的应用程序


- **使用**:

```sh
x mac fw app ls
```

### x mac fw app add

添加应用到防火墙规则


- **使用**:

```sh
x mac fw app add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 应用的路径 |


### x mac fw app rm

从防火墙规则中移除指定应用


- **使用**:

```sh
x mac fw app rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 应用的路径 |


### x mac fw logging

管理防火墙日志记录


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | 显示当前日志记录状态和选项 |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | 启用日志记录 |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | 禁用日志记录 |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | 修改日志记录的选项 |


### x mac fw logging status

显示当前日志记录状态和选项


- **使用**:

```sh
x mac fw logging status
```

### x mac fw logging enable

启用日志记录


- **使用**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

禁用日志记录


- **使用**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

修改日志记录的选项


- **使用**:

```sh
x mac fw logging opt <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Options for Firewall Logging<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

管理防火墙的 Stealth Mode（隐身模式）


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | 查看 Stealth Mode 的当前状态 |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | 启用 Stealth Mode，防止主机响应 ping 和某些扫描 |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | 禁用 Stealth Mode |


### x mac fw stealth status

查看 Stealth Mode 的当前状态


- **使用**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

启用 Stealth Mode，防止主机响应 ping 和某些扫描


- **使用**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

禁用 Stealth Mode


- **使用**:

```sh
x mac fw stealth disable
```