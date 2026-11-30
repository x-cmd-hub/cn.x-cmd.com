---
url: /mod/host/cookbook-1.md
---

# x host - 本地 host 表管理

`x host` 模块用于管理本地主机名与 IP 地址之间的映射关系，方便在本地进行域名解析和测试。  它提供查看、添加、修改和删除主机名映射的功能。

::: warning
注意:
1. `x host` 当前的所有操作都是围绕 `/etc/hosts` 文件进行的; 部分系统可能使用其他文件接管主机名解析，这时 `x host` 模块可能无法生效.
2. 修改 `/etc/hosts` 文件会影响整个系统，也因此需要 sudo 权限.
:::

## 查看主机名映射关系

使用 `cat` 命令可以查看当前所有主机名与 IP 地址的映射关系：

```bash
x host cat
```

可以简写为

```bash
x host
```

## 获取指定主机名的 IP 地址

使用 `get` 命令可以获取指定主机名在本地配置中映射的 IP 地址：

```bash
x host get localhost
```

这将返回 `localhost` 对应的 IP 地址。  你可以替换 `localhost` 为你想要查询的任何主机名。  如果主机名不存在映射，则不会返回任何结果。  命令会提示你输入主机名，你可以使用 `___x_cmd_host___advise_get_candidate` 获取候选主机名列表。

## 编辑主机名映射关系

使用 `ed` 命令可以添加、修改或删除主机名映射关系。

### 添加或修改映射关系

使用 `=` 符号连接主机名和 IP 地址，例如：

```bash
x host ed hub.x-cmd.com=192.168.3.1
```

这将添加或修改 `hub.x-cmd.com` 的映射，使其指向 `192.168.3.1`。  如果 `hub.x-cmd.com` 已经存在，则会更新其 IP 地址；否则，会添加新的映射。

### 删除映射关系

使用 `-` 前缀删除指定主机名的映射关系：

```bash
x host ed -hub.x-cmd.com
```

这将删除 `hub.x-cmd.com` 的映射关系。

## 使用示例

以下是一些 `x host` 命令的示例：

::::ul
:::li 查看所有映射
`x host cat`
:::

:::li 获取 localhost 的 IP
`x host get localhost`
:::

:::li 添加 hub.x-cmd.com 的映射
`x host ed hub.x-cmd.com=192.168.3.1`
:::

:::li 删除 hub.x-cmd.com 的映射
`x host ed -hub.x-cmd.com`
:::
::::

通过 `x host` 模块，你可以方便地管理本地主机名与 IP 地址的映射，从而简化本地开发和测试环境的配置。
