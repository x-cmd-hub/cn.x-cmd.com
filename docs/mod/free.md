---
url: /mod/free.md
---
# x free

显示内存概览 + 前 10 个内存大户（默认智能分组）。Linux 通过 PSS 避免进程共享内存的重复计算；macOS 通过 footprint 获取准确内存占用


::: tip 【Linux 内存计算模型】
基本等式：

  total = used + free + buff/cache



各列含义：

  total     : 总物理内存

  used      : 已使用内存 (= total - free - buff/cache)

  free      : 完全空闲内存

  shared    : tmpfs / shm 共享内存（buff/cache 的子集，通常不可回收）

  buff/cache: 文件缓存页（可回收，但 shared 部分通常不可回收）

  available : 估算可用内存 (≈ free + reclaimable cache，内核自动计算)
:::

::: tip 【macOS 内存模型】
Detail 层字段：

  hardware   : 硬件保留 (= hw.memsize - hw.memsize_usable)

  wired      : 内核保留 (= Pages wired down)，不可交换/压缩

  compressed : 已压缩数据 (= Pages occupied by compressor)

  app        : 应用工作集 (= Anonymous - purgeable)

  purgeable  : 可清除缓存 (= Pages purgeable)

  cache      : 文件缓存 (= File-backed pages)

  available  : 空闲内存 (= Pages free + throttled，不含 speculative)



关键恒等式（Detail 层 = vm_stat 层）：

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【相关工具】进程级分析：x btop, x btm, x ps；底层数据：m mem, vm_stat
:::


## 例子

显示内存使用情况（人类可读格式）

```sh
x free
```

以 CSV 格式输出（单行，适合处理）

```sh
x free --csv
```

以 TSV 格式输出，无表头

```sh
x free --tsv --no-header
```

每 2 秒刷新一次

```sh
x free -s 2
```

每秒刷新，共 10 次

```sh
x free -s 1 -c 10
```

显示内存概览 + top 5 内存进程

```sh
x free --top 5
```

不分组，显示每个进程

```sh
x free --group none
```

按进程名分组

```sh
x free --group cmd
```

显示所有进程（不限数量）

```sh
x free --top all
```

仅显示进程名匹配 chrome 的进程

```sh
x free --filter chrome
```

匹配多个关键词，显示全部

```sh
x free --filter "chrome|node" --top all
```

精确模式，对多进程组做跨进程内存去重（macOS，较慢但准确）

```sh
x free --precise
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x free run](/mod/free/run.md) | 显示内存使用情况 |
| [x free top](/mod/free/top.md) | 显示内存占用 top 进程（等价于 --top） |
