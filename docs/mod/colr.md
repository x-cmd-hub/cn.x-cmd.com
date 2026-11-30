---
url: /mod/colr.md
---
# x colr

颜色查找器，用于查找 ansi color 和相应的颜色编码。（支持 256color 和 RGB ）

## 例子

列出 256 color 中所有颜色的编码和对应的近似颜色

```sh
x colr
```

显示 8-color 的颜色编码表

```sh
x colr 8
```

查找与 green 近似的颜色

```sh
x colr ls green
```

显示 red 的近似颜色

```sh
x colr --red
```

查找与 rgb(0,128,0) 近似的颜色

```sh
x colr 0,128,0
```

查找与 #008000 近似的颜色

```sh
x colr #008000
```

输出彩虹牛， 最小 rgb 颜色为 100， 最大 rgb 颜色为 200， 色域间隔为50

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x colr 8](/mod/colr/8.md) | 显示 8-color 的颜色编码表 |
| [x colr 256](/mod/colr/256.md) | 显示 256-color 的颜色编码表 |
| [x colr fz](/mod/colr/fz.md) | 列出 256 color 中所有颜色的编码和对应的近似颜色 |
| [x colr ls](/mod/colr/ls.md) | 查找与指定 8color 或 256color 颜色相近的颜色 |
| [x colr rgb](/mod/colr/rgb.md) | 查找与指定 RGB 颜色相近的颜色 |
| [x colr rainbow](/mod/colr/rainbow.md) | 彩虹色显示输出内容 |
