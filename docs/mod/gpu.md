---
url: /mod/gpu.md
---
# x gpu

GPU 工具三种模式（sum/info/stat），跨平台统一输出格式


::: tip
想一次看全 GPU 状态？直接 `x gpu`，默认合并 info（硬件能力）和 stat（实时负载）
:::

::: tip
写脚本采集监控数据？`x gpu stat` 只输出实时利用率/显存，适合管道解析
:::

::: tip
想看 Metal 能力、显示器、刷新率这些静态信息？`x gpu info` 不含利用率
:::

::: tip
macOS 上 info 默认缓存 1 天，加 `--fresh` 强制重跑 system_profiler/ioreg
:::

::: tip
只想要基本字段？`x gpu info --simple` 跳过 Metal API 和 IOKit 扩展字段
:::


## 例子

示例: 显示完整 GPU 概览（info + stat）

```sh
x gpu
```

示例: 仅显示静态 GPU 硬件信息

```sh
x gpu info
```

示例: 显示基本 GPU 信息

```sh
x gpu info --simple
```

示例: 强制刷新缓存，重新获取 GPU 信息

```sh
x gpu info --fresh
```

示例: 仅显示实时 GPU 负载

```sh
x gpu stat
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gpu sum](/mod/gpu/sum.md) | 将 "x gpu info" 和 "x gpu stat" 合并输出（等同于直接运行 "x gpu"） |
| [x gpu info](/mod/gpu/info.md) | 仅显示静态 GPU 硬件信息——不含利用率统计 |
| [x gpu stat](/mod/gpu/stat.md) | 仅显示实时 GPU 利用率和内存使用——不含硬件信息 |
