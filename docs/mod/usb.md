---
url: /mod/usb.md
---
# x usb

USB 工具：三种模式（x usb、x usb info、x usb ls），跨平台，支持 TTY 彩色输出


::: tip USB 工具三种模式：
- "x usb"（默认 = sum）：详细设备信息 + 紧凑设备表格
- "x usb info"：key:value 格式的详细 USB 设备信息

  （名称、厂商、序列号、速度、产品 ID、厂商 ID、设备版本、位置）
- "x usb ls"：紧凑设备表格（DEVICE、VENDOR、SPEED、SERIAL）

跨平台（macOS/Linux），支持 TTY 彩色输出。

速度显示人类可读标签：12M (USB 1.1)、480M (USB 2.0)、

5G (USB 3.0)、10G (USB 3.1/3.2)。
:::


## 例子

示例: 显示完整 USB 概览（info + ls 表格）

```sh
x usb
```

示例: 仅显示 USB 设备详细信息

```sh
x usb info
```

示例: 紧凑表格列出 USB 设备

```sh
x usb ls
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x usb sum](/mod/usb/sum.md) | 显示完整 USB 概览（等同于 x usb）。 |
| [x usb info](/mod/usb/info.md) | 以 key:value 格式显示详细 USB 设备信息。 |
| [x usb ls](/mod/usb/ls.md) | 显示紧凑 USB 设备表格。 |
