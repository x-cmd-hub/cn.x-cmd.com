---
url: /mod/disk/cookbook-1.md
---

# APFS 五六个卷别再懵了，x disk 按物理盘分组给你看

macOS 上 `df` 最烦的就是 APFS 容器会把一块盘拆成好几个卷——df 出来五六个挂载点，加起来超过盘的实际容量，看着就懵。到底哪块盘满了？算都算不明白。

`x disk stat` 按「物理磁盘」分组，同一个 APFS 容器的卷自动合并，不用自己心算哪些卷是同一块盘，一眼看懂每块盘的真实使用率。

## 快速上手

```bash
x disk          # 硬件信息 + 使用率表格
```

![x disk](/image/mod/disk.1_1.webp)

常用子命令：

- **`x disk`**：硬件信息（型号、SMART 状态、分区表）+ 使用率表格，最全面
- **`x disk stat`**：只看使用率，按物理磁盘分组，APFS 卷自动合并
- **`x disk ls`**：列出所有磁盘和分区，结构清晰
- **`x disk mount`**：挂载设备到指定目录
- **`x disk umount`**：卸载已挂载的文件系统
- **`x disk device`**：列出或检查可用块设备

## 常见问题

### Q: 为什么 df 和 x disk stat 显示的容量不一样？

因为 APFS 容器的缘故。一块物理盘被 APFS 拆成 Data、Home、VM 等多个卷，`df` 会逐个显示，容易重复计算。`x disk stat` 按「物理磁盘」分组，同一 APFS 容器的卷自动合并，直接反映每块盘的真实使用率。

### Q: stat 和 ls 该看哪个？

- **`x disk stat`**：看使用率——每块盘用了多少、还剩多少，按物理磁盘分组
- **`x disk ls`**：看结构——每块盘有哪些分区，macOS 上等同 `diskutil list`，Linux 上等同 `lsblk`
- **`x disk`**（默认）：硬件信息 + 使用率一起看

### Q: 怎么安全弹出 U 盘？

`x disk eject` 会安全弹出可移动介质。无参数时弹出所有可移动磁盘，也可以指定设备名（`/dev/disk3`）或挂载路径（`/Volumes/USB`）。macOS 上使用 `diskutil eject`，Linux 上优先使用 `udisksctl`。
