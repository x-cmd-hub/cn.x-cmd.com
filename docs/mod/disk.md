---
url: /mod/disk.md
---
# x disk

磁盘工具：设备管理与挂载/卸载，跨平台统一输出，支持 TTY 彩色输出与 --tsv 机器可读格式


::: tip 磁盘工具，包含设备管理和挂载/卸载操作
跨平台统一输出格式，支持 TTY 彩色输出和 --tsv 机器可读格式。
:::


## 例子

示例: 显示完整磁盘概览（info + stat 表格）

```sh
x disk
```

示例: 仅显示磁盘硬件信息

```sh
x disk info
```

示例: 显示基本磁盘信息

```sh
x disk info --simple
```

示例: 强制刷新缓存，重新获取磁盘信息

```sh
x disk info --fresh
```

示例: 显示文件系统使用率表格

```sh
x disk stat
```

示例: TSV 格式输出（脚本友好）

```sh
x disk stat --tsv
```

示例: 列出磁盘和分区

```sh
x disk ls
```

示例: 弹出所有可移动磁盘

```sh
x disk eject
```

示例: 弹出指定磁盘设备

```sh
x disk eject /dev/disk3
```

示例: 挂载设备到挂载点

```sh
x disk mount /dev/sdb1 /mnt/usb
```

示例: 以指定选项挂载设备

```sh
x disk mount /dev/sdb1 /mnt/usb --options rw,noatime
```

示例: 卸载已挂载的文件系统

```sh
x disk umount /mnt/usb
```

示例: 懒惰卸载（即使忙碌也运行）

```sh
x disk umount --lazy /mnt/usb
```

示例: 以只读模式重新挂载

```sh
x disk remount /mnt/usb ro
```

示例: 以读写模式重新挂载

```sh
x disk remount /mnt/usb rw
```

示例: 列出所有可用设备及其挂载状态

```sh
x disk device ls
```

示例: 显示设备详细信息

```sh
x disk device info /dev/sdb
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x disk sum](/mod/disk/sum.md) | 先显示物理磁盘硬件信息，再显示按物理磁盘分组的文件系统使用率表格（等同于运行 "x disk"） |
| [x disk info](/mod/disk/info.md) | 仅显示静态磁盘硬件信息——不含使用率统计。 |
| [x disk stat](/mod/disk/stat.md) | 紧凑表格格式显示文件系统使用率，按物理磁盘分组。 |
| [x disk ls](/mod/disk/ls.md) | 显示磁盘和分区的紧凑表格列表。 |
| [x disk eject](/mod/disk/eject.md) | 弹出可移动介质（U盘、光盘等）。 |
| [x disk mount](/mod/disk/mount.md) | 挂载设备到挂载点目录。 |
| [x disk umount](/mod/disk/umount.md) | 卸载已挂载的文件系统。 |
| [x disk remount](/mod/disk/remount.md) | 以不同选项重新挂载文件系统。 |
| [x disk device](/mod/disk/device.md) | 列出或检查可用块设备。 |
