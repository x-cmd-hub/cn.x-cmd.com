---
url: /mod/ascii.md
---
# x ascii

ascii 模块是为处理 ASCII 相关任务（如查询 ASCII 码表、以 ASCII 艺术画显示字符、图片和艺术烟花等）而设计的模块。

除了 table 子命令采用 shell/awk 实现外，其余的命令都采用 pkg 或 npm 来按需下载运行，例如 cfont 和 map 采用托管在 npm 上的模块，并通过 deno 以最小权限方式按需下载运行。

## 例子

示例: 查看 ASCII 码表

```sh
x ascii table
```

示例: 查看小写字母的 ASCII 码

```sh
x ascii table lower
```

示例: 查看 Ctrl-A 的 ASCII 码

```sh
x ascii table ^A
```

示例: 查看十六进制 0x41 对应的字符

```sh
x ascii table 0x41
```

示例: 将 'x-cmd' 转为 ASCII 艺术字

```sh
x ascii cfont x-cmd
```

示例: 设置红蓝渐变色艺术字

```sh
x ascii cfont x-cmd -g red,blue
```

示例: 居中显示并设置红色背景

```sh
x ascii cfont x-cmd -a center -b red
```

示例: 显示 ASCII 烟花动画 demo 1

```sh
x ascii firework -d 1
```

示例: 绘制 1-10 的 ASCII 折线图

```sh
seq 1 10 | x ascii graph
```

示例: 在终端显示 ASCII 世界地图

```sh
x ascii map
```

示例: 将图片转换为 ASCII 艺术画

```sh
x ascii imagec photo.jpg
```

示例: 在终端渲染 Mermaid 图表

```sh
x ascii mermaid
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ascii table](/mod/ascii/table.md) | 查询 ASCII 码列表 |
| [x ascii cfonts](/mod/ascii/cfonts.md) | 将字符串转为 ASCII 艺术字 |
| [x ascii imagec](/mod/ascii/imagec.md) | 采用 ascii-image-converter 将图片转为 ASCII 艺术画 |
| [x ascii map](/mod/ascii/map.md) | 查看世界地图 |
| [x ascii graph](/mod/ascii/graph.md) | 绘制 ASCII 折线图 |
| [x ascii mermaid](/mod/ascii/mermaid.md) | 在终端中渲染 Mermaid 图表 |
| [x ascii firework](/mod/ascii/firework.md) | 下载并运行 firework-rs 来模拟 ASCII 艺术烟花（按 esc 退出程序） |
