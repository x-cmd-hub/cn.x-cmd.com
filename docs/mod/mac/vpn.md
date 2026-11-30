---
url: /mod/mac/vpn.md
---
# x mac vpn

管理 VPN 连接

## 例子

列出所有可用的 VPN 连接

```sh
x mac vpn ls
```

启动名为 MyVPN 的 VPN 连接

```sh
x mac vpn start MyVPN
```

断开名为 MyVPN 的 VPN 连接

```sh
x mac vpn stop MyVPN
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | 列出当前可用的 VPN 连接 |
| [x mac vpn status](#x-mac-vpn-status) | 查看指定 VPN 连接的状态 |
| [x mac vpn show](#x-mac-vpn-show) | 显示指定 VPN 连接的配置信息 |
| [x mac vpn start](#x-mac-vpn-start) | 启动指定 VPN 连接 |
| [x mac vpn stop](#x-mac-vpn-stop) | 断开指定 VPN 连接 |


### x mac vpn ls

列出当前可用的 VPN 连接


- **使用**:

```sh
x mac vpn ls
```

### x mac vpn status

查看指定 VPN 连接的状态


- **使用**:

```sh
x mac vpn status <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | VPN 名称 |


### x mac vpn show

显示指定 VPN 连接的配置信息


- **使用**:

```sh
x mac vpn show <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | VPN 名称 |


### x mac vpn start

启动指定 VPN 连接


- **使用**:

```sh
x mac vpn start <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | VPN 名称 |


### x mac vpn stop

断开指定 VPN 连接


- **使用**:

```sh
x mac vpn stop <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | VPN 名称 |
