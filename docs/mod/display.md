---
url: /mod/display.md
---
# x display

显示器工具四种模式：
- "x display"（默认 = sum）：详细显示器信息 + 紧凑显示器表格
- "x display info"：key:value 格式的详细显示器属性

  （名称、类型、分辨率、刷新率、连接方式、序列号、产品/厂商 ID）
- "x display ls"：紧凑表格（DISPLAY、TYPE、RESOLUTION、REFRESH、CONNECTION）
- "x display stat"：实时显示器状态（亮度）

跨平台（macOS/Linux/Windows），支持 TTY 彩色输出。

数据来源：

  macOS — system_profiler SPDisplaysDataType（文本 + JSON）

  Linux — xrandr（/sys/class/drm 作为后备）

  Windows — wmic Win32_DesktopMonitor

## 例子

示例: 显示完整显示器概览（info + ls 表格）

```sh
x display
```

示例: 仅显示显示器详细信息

```sh
x display info
```

示例: 强制刷新缓存，重新获取显示器信息

```sh
x display info --fresh
```

示例: 紧凑表格列出显示器

```sh
x display ls
```

示例: 显示实时亮度状态

```sh
x display stat
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x display sum](/mod/display/sum.md) | 显示完整显示器概览（等同于 x display）。 |
| [x display info](/mod/display/info.md) | 以 key:value 格式显示详细显示器属性。 |
| [x display ls](/mod/display/ls.md) | 显示紧凑表格。 |
| [x display stat](/mod/display/stat.md) | 显示实时显示器状态。 |
