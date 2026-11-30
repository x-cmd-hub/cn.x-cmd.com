---
url: /mod/mac/disk.md
---
# x mac disk

管理磁盘

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | 显示磁盘列表 |
| [x mac disk info](#x-mac-disk-info) | 查看磁盘信息 |
| [x mac disk eject](#x-mac-disk-eject) | 弹出所有可以弹出的磁盘 |
| [x mac disk fs](#x-mac-disk-fs) | 列出 MacOS 系统支持的文件系统类型 |


### x mac disk list

显示磁盘列表


- **使用**:

```sh
x mac disk list|ls
```

### x mac disk info

查看磁盘信息


- **使用**:

```sh
x mac disk info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 磁盘标识，如 /dev/disk0 |


### x mac disk eject

弹出所有可以弹出的磁盘


- **使用**:

```sh
x mac disk eject
```

### x mac disk fs

列出 MacOS 系统支持的文件系统类型


- **使用**:

```sh
x mac disk fs
```