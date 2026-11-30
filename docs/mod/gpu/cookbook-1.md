---
url: /mod/gpu/cookbook-1.md
---

# macOS 上看 GPU 负载，终于不用来回翻了

macOS 上看 GPU 负载挺费劲——系统报告只有硬件信息，Activity Monitor 又看不到 GPU 利用率。跑模型或者调试图形的时候，经常想知道 GPU 到底在不在干活，但就是找不到一个地方同时看到硬件信息和当前负载。

`x gpu` 把硬件信息和实时负载合在一起了，一个命令全搞定。

## 快速上手

```bash
x gpu          # 硬件信息 + 实时负载
```

![x gpu](/image/mod/gpu.1_1.webp)

子命令按需拆分：

- **`x gpu`**：硬件信息 + 实时负载一起看，最全面
- **`x gpu info`**：只看硬件信息——GPU 型号、核心数、Metal 版本等静态字段
- **`x gpu stat`**：只看实时负载——GPU 利用率和显存占用

## 常见问题

### Q: GPU 利用率包含哪些指标？

`x gpu stat` 输出三个维度的利用率：**GPU 利用率**（整体计算负载）、**渲染器利用率**（渲染管线负载）、**Tiler 利用率**（顶点处理负载）。三个指标结合起来才能全面判断 GPU 的工作状态，单看一个可能误判。

### Q: 为什么 info 里会显示显示器信息？

macOS 的 `system_profiler SPDisplaysDataType` 把 GPU 和显示器信息放在一起报告，`x gpu info` 保留了这些信息，方便一次性评估整台机器的图形能力——GPU 规格、Metal 能力、接了什么显示器，一个命令全看到。

### Q: Metal 能力字段和实际性能有什么关系？

`raytracing: True` 表示硬件支持光线追踪加速，但实际性能取决于 GPU 型号——M1 的光线追踪性能远低于 M3。这些字段更适合用来**判断功能可用性**（能不能跑），而非评估性能高低（跑多快）。性能评估应看 `x gpu stat` 的实时利用率。

### Q: Linux 上 NVIDIA 显卡的利用率数据为什么读不到？

`x gpu stat` 在 Linux 上通过 `/sys/class/drm/card*/device/` 读取 `gpu_busy_percent` 和 `mem_busy_percent`，零依赖。但 NVIDIA 闭源驱动（`nvidia` 驱动模块）**不通过 DRM 子系统暴露完整的利用率数据**，`/sys/class/drm/` 下可能没有对应条目或数据为空。

### Q: 双 GPU 笔记本上核显和独显的数据有什么区别？

Linux 笔记本常见核显（Intel/AMD）+ 独显（NVIDIA）的双 GPU 配置。`x gpu` 会列出所有 `/sys/class/drm/` 下的显卡设备，但要注意：

- 核显的利用率数据通常完整可用
- 独显的利用率数据取决于驱动类型
- 切换活跃 GPU（如使用 `prime-run` 或 `optimus-manager`）后，建议用 `x gpu info --fresh` 强制刷新缓存
