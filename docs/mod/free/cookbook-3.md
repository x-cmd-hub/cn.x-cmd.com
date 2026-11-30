---
url: /mod/free/cookbook-3.md
---

# Linux 内存模型与 x free 的解读

## Linux 内存统计的真相

Linux 内核采用**机会主义缓存**策略：只要有空闲内存，就用来缓存文件数据；一旦应用需要内存，缓存会立即释放。

`x free` 读取 `/proc/meminfo` 提供内存概览：

```
              total       used        free   shared  buff/cache   available
Mem:          31Gi        25Gi       2.1Gi    1.2Gi       4.2Gi        5.8Gi
Swap:         3.0Gi       2.5Gi      471Mi
```

## 字段含义

| 字段 | 来源 | 说明 |
|------|------|------|
| **total** | MemTotal | 总物理内存 |
| **used** | MemTotal - MemFree | 已使用内存（包含缓存） |
| **free** | MemFree | 完全空闲内存 |
| **shared** | Shmem | tmpfs 等共享内存 |
| **buff/cache** | Buffers + Cached | 文件缓存和缓冲区 |
| **available** | MemAvailable | 内核估算的可用内存 |

**关键理解**：`used` 高不代表内存紧张，因为 `buff/cache` 可以随时回收。

## 恒等式

```
total = used + free
used  = 应用程序 + 内核数据 + buff/cache
available ≈ free + 可回收的 buff/cache
```

`available` 是内核估算值，通常小于 `free + buff/cache`，因为部分缓存是活跃文件页，不能立即丢弃。

## 与 macOS 版本的差异

macOS 版本采用 **Detail/vm_stat 双层视图**处理复杂的内存压缩模型，而 Linux 版本保持**单层标准格式**：

- Linux 没有内存压缩机制（compressed 列）
- Linux 的 `buff/cache` 相当于 macOS 的 `cache + purgeable`
- Linux 使用标准 `free` 命令格式，便于用户迁移

## 颜色编码

| 元素 | 颜色 | 含义 |
|------|------|------|
| **Mem:/Swap:** 标签 | 青色 | 内存标识 |
| **used** | 根据使用率变色 | >80% 红色，50-80% 黄色，<50% 绿色 |
| **free/available** | 根据可用比例变色 | 充足绿色，紧张红色 |
| **buff/cache** | 绿色 | 可回收缓存 |

颜色提示内存压力程度，而非绝对可回收性。

## 什么时候需要担心

| 场景 | 判断标准 | 建议 |
|------|----------|------|
| 🟢 **健康** | `available` > 20% total | 无需操作 |
| 🟡 **注意** | `available` < 10% total | 关注趋势 |
| 🔴 **危险** | `available` < 5% total | 关闭应用或增加内存 |

**Swap 使用**：少量使用正常，>80% 说明内存严重不足。
