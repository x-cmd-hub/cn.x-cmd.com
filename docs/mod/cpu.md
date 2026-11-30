---
url: /mod/cpu.md
---
# x cpu

CPU 工具三种模式：
- "x cpu"（默认 = sum）：静态信息 + 实时负载，一次看全
- "x cpu info"：仅静态硬件信息（型号、缓存、ARM 特性等）
- "x cpu stat"：仅实时 CPU 负载（总体 + 每核利用率）

另外支持字节序检测。跨平台统一输出。


::: tip
在 Apple Silicon Mac（如 M1/M2/M3）上，前 2 个核（cpu0、cpu1）是能效核 (E-core)，其余 8 个核是性能核 (P-core)。运行 `x cpu` 或 `x cpu stat` 即可看到每个核的实时负载与归属。
:::


## 例子

示例: 显示完整 CPU 概览（info + stat）

```sh
x cpu
```

示例: 仅显示静态 CPU 硬件信息

```sh
x cpu info
```

示例: 显示基本 CPU 信息

```sh
x cpu info --simple
```

示例: 仅显示实时 CPU 负载

```sh
x cpu stat
```

示例: 检测系统字节序

```sh
x cpu endianness
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cpu sum](/mod/cpu/sum.md) | 先显示所有静态硬件字段，再追加实时 CPU 负载统计（等同于直接运行 "x cpu"） |
| [x cpu info](/mod/cpu/info.md) | 仅显示静态 CPU 硬件信息——不含负载统计。 |
| [x cpu stat](/mod/cpu/stat.md) | 仅显示实时 CPU 负载统计——不含硬件信息。 |
| [x cpu endianness](/mod/cpu/endianness.md) | 检测系统字节序（l 小端，b 大端） |
