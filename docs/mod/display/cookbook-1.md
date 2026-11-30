---
url: /mod/display/cookbook-1.md
---

# 多个显示器傻傻分不清？x display 一个表格全列出来

接了多个显示器的时候，想搞清楚哪个是哪个、分辨率多少、走的什么接口——得去翻系统设置，点来点去找半天。调试显示问题的时候更头疼，想看各屏实时亮度，macOS 也没有直接的命令。

`x display` 把这些信息理清楚直接输出，一个表格全有。

## 快速上手

```bash
x display          # 详细信息 + 紧凑表格
```

![x display](/image/mod/display.1_1.webp)

两种模式按需切换：

- **`x display`**：详细信息和紧凑表格一起输出，信息最全
- **`x display ls`**：只看紧凑表格——分辨率、刷新率、连接方式、主显示器标记
- **`x display stat`**：看各屏的实时亮度

## 常见问题

### Q: 为什么 info 显示的分辨率和实际不一样？

macOS Retina 显示器有「逻辑分辨率」和「物理像素分辨率」两个概念。系统设置里看到的是逻辑分辨率（如 2560x1440），而 `x display info` 会同时显示像素分辨率（如 5120x2880）。两者是 2x 的关系，不是显示有误。

### Q: stat 里看不到某个屏幕的亮度？

`x display stat` 通过 CoreDisplay API（macOS）或 xrandr（Linux）获取亮度。部分外接显示器不支持亮度查询（尤其走 HDMI 的老旧型号），这种情况下该屏幕的亮度值会缺失。详见上方「DDC/CI 与亮度控制」章节。

### Q: 连接方式有哪些？

`x display` 会显示显示器的连接方式，常见类型包括：**HDMI**、**USB-C / DisplayPort**（USB-C Alt Mode）、**Thunderbolt**。具体显示什么取决于显示器和线缆的实际连接方式，macOS 通过 `system_profiler` 获取这些信息。

### Q: 热插拔显示器后 ls 里看不到新屏幕？

显示器数据有缓存。热插拔后使用 `--fresh` 参数强制刷新：

```bash
x display ls --fresh       # 重新检测所有显示器
```
