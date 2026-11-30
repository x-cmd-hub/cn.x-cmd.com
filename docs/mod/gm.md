---
url: /mod/gm.md
---
# x gm

GraphicsMagick 是一个强大的图像处理工具，类似于 ImageMagick。

本模块是为了帮助用户在没有 graphicsmagick 的环境中，使用 pixi 快速安装并使用 graphicsmagick。

关于 pixi，请访问 https://prefix.dev/ 或者 'x pixi --help'。

## 例子

将 jpg 格式照片转为 png 格式

```sh
x gm convert test.jpg test.png
```

调整图片的大小

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

查看转换图片支持的格式

```sh
x gm convert -list formats
```

相当于 `gm -help` 命令

```sh
x gm -- -help
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gm --](/mod/gm/--.md) | 直接运行 gm 命令 |
