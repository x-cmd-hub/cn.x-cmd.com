---
url: /mod/hw.md
---
# x hw

外设硬件工具三种模式：x hw（默认=sum）、x hw info、x hw ls、x hw --fresh。跨平台（macOS/Linux），支持 TTY 彩色输出。

## 例子

示例: 显示完整外设概览（外设表格 + 网络接口）

```sh
x hw
```

示例: 显示详细外设信息

```sh
x hw info
```

示例: 紧凑表格列出所有外设

```sh
x hw ls
```

示例: 强制刷新缓存并显示概览

```sh
x hw --fresh
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hw sum](/mod/hw/sum.md) | 默认子命令（等同于直接运行 x hw）。显示外设概览表格，然后显示网络接口表格。 |
| [x hw info](/mod/hw/info.md) | 以 key:value 格式显示详细外设信息。段落：蓝牙、音频、摄像头、读卡器、电池、Thunderbolt、HID。 |
| [x hw ls](/mod/hw/ls.md) | 显示紧凑设备表格，列：TYPE、DEVICE、DETAIL。 |
