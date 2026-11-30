---
url: /mod/ip.md
---
# x ip

x ip 用于查询 IP 地址信息，包括本机 IP 地址和指定 IP 地址的地理位置。

## 例子

列出本机所有的 IP 地址

```sh
x ip
```

获取当前 IP 地址的地理位置

```sh
x ip geolite
```

获取 IP 地址 8.8.8.8 的地理位置

```sh
x ip geolite 8.8.8.8
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ip geolite](/mod/ip/geolite.md) | 通过 ipinfo.io 网站获取 IP 地址的地理位置 |
| [x ip ls](/mod/ip/ls.md) | 列出本机所有的 IP 地址 |
| [x ip info](/mod/ip/info.md) | 显示 IP 地址的分类属性 |
| [x ip c](/mod/ip/c.md) | 显示 ifconfig, ipconfig 的相关信息 |
| [x ip a](/mod/ip/a.md) | 显示 ip addr 的相关信息 |
| [x ip cidr](/mod/ip/cidr.md) | 显示 IP 地址 CIDR 的相关信息 |
| [x ip iter](/mod/ip/iter.md) | 遍历打印子网中所有的 IP |
| [x ip map](/mod/ip/map.md) | 从指定网段中找出活跃的主机IP |
| [x ip tps](/mod/ip/tps.md) | 使用 tcp 请求并行发现端口 |
