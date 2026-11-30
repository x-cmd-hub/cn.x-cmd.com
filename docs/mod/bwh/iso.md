---
url: /mod/bwh/iso.md
---
# x bwh iso

管理 VPS 的 ISO 镜像。

## 例子

查看已安装的镜像信息及提供安装的镜像信息。

```sh
x bwh iso
```

查看当前安装的镜像信息

```sh
x bwh iso current
```

设置要从中启动的 ISO 镜像为 ubuntu-20.04-x86_64

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | 查看当前的镜像信息 |
| [x bwh iso ls](#x-bwh-iso-ls) | 查看可用操作系统阵列 |
| [x bwh iso unmount](#x-bwh-iso-unmount) | 删除 ISO 镜像，并配置 VM 从主存储中启动。 |
| [x bwh iso mount](#x-bwh-iso-mount) | 设置要从中启动的 ISO 镜像。 |


### x bwh iso current

查看当前的镜像信息


- **使用**:

```sh
x bwh iso current
```

### x bwh iso ls

查看可用操作系统阵列


- **使用**:

```sh
x bwh iso ls
```

### x bwh iso unmount

删除 ISO 镜像，并配置 VM 从主存储中启动。


- **使用**:

```sh
x bwh iso unmount
```

### x bwh iso mount

设置要从中启动的 ISO 镜像。


- **使用**:

```sh
x bwh iso mount
```