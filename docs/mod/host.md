---
url: /mod/host.md
---
# x host

通过 /etc/hosts 文件管理本地主机名到 IP 地址的映射。

提供安全编辑功能，包括自动备份和 sudo 权限处理。


::: tip 使用 'x host' 或 'x host app' 进行带分页的交互式显示
使用 'x host cat' 在管道脚本中获取完整输出

编辑功能需要 sudo 权限修改 /etc/hosts
:::


## 例子

示例: 智能分页显示 hosts 文件

```sh
x host
```

示例: 查看所有主机名映射(适合管道)

```sh
x host cat
```

示例: 获取 localhost 的 IP 地址

```sh
x host get localhost
```

示例: 添加本地开发域名映射

```sh
x host ed myapp.local=192.168.1.100
```

示例: 删除指定主机名映射

```sh
x host ed -myapp.local
```

示例: 交互式模糊查找 hosts

```sh
x host fz
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x host cat](/mod/host/cat.md) | 显示 hosts 文件内容 |
| [x host get](/mod/host/get.md) | 获取指定主机名的 IP 地址 |
| [x host ed](/mod/host/ed.md) | 编辑 hosts 文件条目 |
| [x host fz](/mod/host/fz.md) | 交互式模糊查找 hosts |
| [x host app](/mod/host/app.md) | 智能分页显示 hosts |
